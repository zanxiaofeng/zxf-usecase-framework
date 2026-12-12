---
paths:
  - "**/src/main/**/domain/**/*.java"
  - "**/src/main/**/application/**/*.java"
  - "**/src/main/**/infrastructure/**/*.java"
  - "**/src/main/**/interfaces/**/*.java"
---
# 四层架构规范（Hexagonal + UseCase）

> 唯一职责：定义当前架构的依赖方向、包归属和组件契约。通用编码、API、持久化、事务等不得在本文件复制。

## Mandatory Guide Routing（动工前必读）

- IF 新增/修改功能、端点或任何 `src/test/**` 文件 -> MUST 读 `docs/guides/testing.md`。
- IF 新增/修改消费者契约或 Contract 测试 -> MUST 读 `docs/guides/contract-test.md`。
- IF 实现下游 HTTP/SFTP -> MUST 读 `docs/guides/downstream-conventions.md`。
- IF 全局异常、配置校验、日志基建、NullAway/Lombok/依赖或并发工具 -> MUST 读 `docs/guides/spring-boot-recipes.md`。
- IF Entity 模板、N+1 或 H2/MySQL 映射 -> MUST 读 `docs/guides/persistence-recipes.md`。
- IF 规划/执行 Flyway 迁移 -> MUST 读 `db-migration.md`（已含回填与破坏性变更模式）。
- IF 执行评审或判空治理 -> MUST 读 `docs/guides/code-review.md` 或 `docs/guides/null-check-governance.md`。

## 1. 分层与依赖

| 层 | 允许依赖 | 禁止依赖 |
|----|----------|----------|
| Domain | JDK、Jakarta Persistence、Spring Data 分页类型、spring-core Assert、spring-web HttpStatus、已登记 Lombok | application、infrastructure、interfaces |
| Application | domain、自己的 port/in 与 port/out、事务/事件等 Spring 应用类型 | infrastructure、interfaces |
| Infrastructure | domain、application/port/out（仅为实现 Adapter） | application 其他类型、interfaces |
| Interfaces | application port/in 与 DTO；domain 仅 ErrorCode/BusinessException | infrastructure、Repository/Client 实现 |

- 依赖恒指向内圈；Domain 的 Spring 类型是登记例外，不宣称零框架纯领域层，新增框架依赖必须登记。
- Controller 只依赖 UseCase Port；Service 不注入 JpaRepository/RestClient 等技术实现。

## 2. 包结构与组件

```text
{base-package}/
├── domain/
│   ├── common/                       # BusinessException + ErrorCode
│   └── {entity}/
│       ├── {Entity}.java             # 聚合/Entity + 领域方法
│       ├── {Entity}Status.java
│       ├── vo/                       # 可选不可变 VO
│       └── {Entity}Repository.java   # 仓储 Port（纯 Java 接口）
├── application/
│   ├── port/in/{Entity}UseCase.java   # Controller/Consumer/Scheduler 共用入口
│   ├── port/out/{Service}Client.java # 下游能力 Port
│   └── {entity}/
│       ├── dto/                      # Create/Update Request、Query、Response record
│       ├── mapper/{Entity}Mapper.java
│       ├── {Entity}Service.java      # 实现 UseCase，无 Impl 后缀
│       └── event/                    # 提交后副作用监听器（按需）
├── infrastructure/
│   ├── persistence/                  # {Entity}JpaRepository + {Entity}JpaAdapter
│   ├── downstream/{Service}ClientImpl.java
│   └── config/
└── interfaces/
    ├── common/ApiResponse.java + GlobalExceptionHandler.java
    └── {entity}/{Entity}Controller.java
```

| 组件 | 强制契约 |
|------|----------|
| Entity | 业务不变量与自身状态方法；JPA/版本/equals 规则见 `db-conventions.md` |
| Repository Port | 按聚合定义领域视角方法；命名 `findBy{Field}` / `existsBy{Field}`；单值返回 `Optional<T>`、集合返回 `List<T>` / `Page<T>`；不返回 DTO，不暴露 Spring Data 实现细节 |
| UseCase Port | 表达用例契约；单实现仍保留，因为多入口共享同一契约，而非为未来投机抽象 |
| Service | `{Entity}Service implements {Entity}UseCase`，只做用例编排与 DTO↔Domain 转换；类级只读事务、写方法覆盖，细则见 `service-conventions.md` |
| Out Port / Impl | 方法表达业务能力；实现归 infrastructure，事务外副作用经事件执行 |
| Mapper | 无状态手动映射，位置与转换规则见 `java-coding-standard.md` §3 |
| Controller | 入口形态与响应写法见 `api-conventions.md` §2 |

```java
// 入站端口（application/port/in）：Controller/Consumer/Scheduler 共用的用例契约，由 {Entity}Service 实现
public interface {Entity}UseCase { {Entity}Response create(Create{Entity}Request request); }

// 仓储 Port（domain/{entity}）：纯 Java 接口，按聚合定义领域视角方法，不泄漏 Spring Data 类型
public interface {Entity}Repository {
    {Entity} save({Entity} entity);
    Optional<{Entity}> findById(Long id);
    Optional<{Entity}> findByName(String name);
    boolean existsByName(String name);
    Page<{Entity}> findAll(Pageable pageable);
}

// 出站端口（application/port/out）：下游能力契约，实现在 infrastructure/downstream
public interface {Service}Client { boolean sendNotification({Entity}CreatedEvent event); }

// 持久化桥接（infrastructure/persistence）
public interface {Entity}JpaRepository extends JpaRepository<{Entity}, Long> { }
@Component @RequiredArgsConstructor
public class {Entity}JpaAdapter implements {Entity}Repository {
    private final {Entity}JpaRepository jpaRepository;
}
```

## 3. 用例命名与数据流

- UseCase/Service 方法：`create`、`findById`、`list`、`update`、`delete`、明确业务动词；类名已限定 Entity，不重复后缀。
- 写链：Controller → UseCase → Service → Domain Repository Port ← JpaAdapter → JpaRepository。
- 读链可复用同一模型，返回 Response DTO；只有出现独立读模型证据时才演进架构，不在本变体偷加投影链。
- Domain Event 在 application 发布/监听；AFTER_COMMIT 监听器调用 Out Port，不将进程内事件当可靠队列。
- 分页默认 Spring Data Pageable，Controller 限制最大页大小；响应转换用 `page.map` 保持分页元数据。

## 4. 测试与新增模块

- Domain/Service 使用纯 Mockito 单测；JpaAdapter 用 `@DataJpaTest`；HTTP 用 RANDOM_PORT + RestTestClient + H2，测试基建沿用项目现状。
- **新增模块顺序（每层先写该层的失败测试，再写实现；TDD 流程见 `docs/guides/testing.md`）**：Domain Port/Entity → UseCase 与 DTO → Service → Adapter/ClientImpl → Controller → Flyway 迁移。
- 每个模块检查：依赖未反向、Controller 未穿透、可变 Entity 有 @Version、事务内无下游、错误只新增 ErrorCode、外部行为有测试。
