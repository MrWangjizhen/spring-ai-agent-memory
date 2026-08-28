# Design Tradeoffs

这份文档记录 Spring AI Agent Memory 的设计思路、备选方案、关键取舍和已经踩过的坑。它面向维护者、接入方和代码评审者，帮助判断这个 starter 适合解决什么问题，以及哪些边界需要业务系统自己承担。

## 设计目标

- 可插拔：业务方可以替换画像存储、长期记忆存储、metadata index、路由器、抽取器、隐私过滤器和上下文构建器。
- 非侵入：业务 Agent 不需要把记忆逻辑写进自己的对话方法里，通过 Spring AI `Advisor` 接入。
- starter 化：默认能在 Spring Boot 应用中自动装配，同时避免强制引入 MongoDB、Qdrant 等生产依赖。
- 可管理：长期记忆不只要能被向量召回，还要能列表、导出、过滤和删除。
- 可观察：记忆准备、跳过、画像更新、长期记忆保存和异常需要暴露 Micrometer 指标。
- 可演进：数据模型保留 schema version，为后续迁移和兼容留出口。

## 核心设计思路

### Advisor 作为入口

`AgentMemoryAdvisor` 是对业务应用最小侵入的接入点。它在请求前准备记忆上下文，在响应后触发异步记忆更新。业务代码只需要在 `ChatClient` 中注册 advisor，并在请求参数中传入 `userId`、`chatId` 和授权信息。

这种设计把记忆能力放在 Spring AI 的标准扩展链路里，避免把记忆读取、路由、抽取和写入逻辑散落到具体 Agent 方法中。

### Service 负责编排

`AgentMemoryService` 负责主流程编排：

- 检查开关、用户禁用状态和授权。
- 加载用户画像。
- 调用 `MemoryRouter` 判断是否需要检索和写入记忆。
- 调用 `LongTermMemoryStore` 检索相关长期记忆。
- 调用 `MemoryContextBuilder` 构建 prompt 上下文。
- 在响应后异步调用 `MemoryExtractor`、`MemoryPrivacyFilter`、`ProfileMerger` 和存储接口。

这样可以让 advisor 保持轻量，也让核心流程更容易单测。

### 路由和抽取分离

`MemoryRouter` 只回答本轮对话是否需要检索长期记忆、是否更新画像、是否保存长期记忆，以及对话类型、重要程度和主题。

`MemoryExtractor` 负责从用户输入和模型回复中抽取结构化画像增量和长期记忆内容。

二者分离后，业务方可以使用本地小模型做路由，用更强模型做抽取，也可以完全替换成规则实现。

### 向量存储和 metadata index 分离

`LongTermMemoryStore` 面向相似度检索和写入，适合对接 Qdrant 这类向量库。

`LongTermMemoryIndex` 面向管理查询，负责列表、分页、导出、过滤和精确删除。当前提供内存实现和 MongoDB 实现。

这两个接口分离是项目走向可用 starter 的关键。向量库擅长召回相似内容，但不一定提供完整可靠的 metadata 扫描、分页和审计能力。

## 备选方案与取舍

### 方案一：侵入业务代码 vs Advisor

最初可以把记忆逻辑直接写进业务 Agent 的对话方法中，例如先查画像，再查长期记忆，再拼 prompt，最后保存记忆。

这个方案实现快，但问题明显：

- 业务代码和记忆代码强耦合。
- 每个 Agent 都要重复处理用户、授权、异常和指标。
- starter 很难复用。

最终选择 `AgentMemoryAdvisor`，因为它更符合 Spring AI 的扩展方式，也更容易被业务项目按需启用或移除。

### 方案二：一个大 Store vs 多个存储接口

一个 `MemoryStore` 可以同时保存画像、长期记忆、向量和索引，接口看起来简单。

但它会带来几个问题：

- 用户画像和长期记忆生命周期不同。
- 向量检索和管理查询能力不同。
- MongoDB、Qdrant、内存实现会被迫实现自己不擅长的能力。

最终拆成 `UserProfileStore`、`LongTermMemoryStore` 和 `LongTermMemoryIndex`。接口数量增加了，但边界更清楚，也更容易组合。

### 方案三：Qdrant 一把梭 vs 向量库 + metadata index

只用 Qdrant 保存长期记忆可以减少组件数量，写入和检索也直观。

但 Spring AI `VectorStore` 抽象主要面向相似度检索和按 metadata 删除，不可靠支持：

- 按用户列出全部长期记忆。
- 分页导出。
- 按 memoryId 精确管理。
- 复杂过滤和审计。

最终选择向量库负责召回，metadata index 负责管理。默认内存实现用于开发测试，生产建议用 MongoDB 或业务自定义 index。

### 方案四：同步写入 vs 异步写入

同步写入可以让主对话响应和记忆状态更一致，但会明显增加响应延迟，也会把模型抽取、存储异常暴露到用户主链路。

最终选择响应后异步写入：

- 主对话体验更稳定。
- 记忆失败不会直接导致对话失败。
- 异常通过日志和指标观察。

代价是记忆写入不是强一致的。需要强一致的业务应自行封装同步流程或替换编排实现。

### 方案五：starter 强依赖 MongoDB/Qdrant vs 用户按需引入

如果 starter 直接依赖 MongoDB 和 Qdrant，接入方开箱即用成本更低。

但这会让所有使用者都承担不需要的依赖、自动装配条件和版本冲突风险。

最终 starter 只依赖 autoconfigure。MongoDB 和 Qdrant 是可选能力，由业务项目按需引入相关 starter 或声明自定义 Bean。

### 方案六：规则路由 vs 模型路由

规则路由可控、便宜、稳定，但难以判断复杂对话是否值得写入记忆或检索长期记忆。

模型路由更灵活，但会带来成本、延迟和不可完全确定的问题。

当前默认提供模型路由接口，同时允许业务方替换 `MemoryRouter`。对确定性要求高的系统应使用自定义规则路由。

### 方案七：直接追加画像 vs ProfileMerger

直接追加画像实现最简单，但会让用户画像快速膨胀，并产生互相矛盾的事实。

当前 `ProfileMerger` 按 key 和 confidence 做基础合并，避免无限追加。它不是完整冲突解决系统，复杂业务仍应替换自己的合并策略。

## 踩过的坑

### 强绑定具体模型 Bean

早期实现容易直接依赖某个 `ollamaChatModel`。这对业务项目可用，但对 starter 不合适。

starter 必须允许业务方通过 Bean 名称或自定义 Bean 决定路由模型和抽取模型，也必须在没有 `ChatModel` 时仍能创建管理和存储 Bean。

### Qdrant 不能承担完整管理 API

Qdrant 适合向量检索，但 Spring AI `VectorStore` 抽象不提供可靠的全量 metadata 列表能力。

如果管理 API 直接依赖 `LongTermMemoryStore.listByUserId`，Qdrant 实现就会天然不完整。引入 `LongTermMemoryIndex` 后，管理查询才有稳定落点。

### 自动装配退让条件容易写错

当 `@Bean` 方法返回具体类型时，`@ConditionalOnMissingBean` 默认判断可能只覆盖具体类型，不能按接口完整退让。

这次修正中，内存长期记忆 Bean 返回 `InMemoryLongTermMemoryStore`，但退让条件必须显式写成 `@ConditionalOnMissingBean(LongTermMemoryStore.class)`，否则用户自定义 `LongTermMemoryStore` 时默认内存实现仍可能被创建。

### starter jar 为空是正常现象

`agent-memory-spring-boot-starter` 是依赖聚合入口，不承载业务类。构建时提示 jar 为空是正常的，不代表 starter 失效。

### 管理 API 不能只看检索能力

相似度检索能回答“哪些记忆和当前问题相关”，但管理 API 还需要回答“某个用户有哪些记忆”“按时间范围删除哪些记忆”“如何导出用户数据”。

这两类问题的数据访问模式完全不同，必须拆开设计。

### 基础脱敏不能宣称合规

默认 `BasicMemoryPrivacyFilter` 只是正则脱敏邮箱、手机号和身份证号。它可以降低明显敏感信息落库概率，但不能替代合规级 PII 检测、授权记录、删除审计和数据保留策略。

## 当前边界

本组件是 Agent 记忆编排 starter，不是完整 Agent 框架、知识库系统、审计系统或合规平台。

它适合为 Spring AI 应用提供可插拔的用户画像和长期记忆能力，但业务侧仍需要负责：

- 用户身份和租户隔离。
- 授权、撤回授权和审计。
- 数据保留周期。
- 更严格的 PII 检测。
- 生产级向量库和 metadata index 运维。
- 对模型输出和记忆抽取结果的业务校验。

## 后续演进方向

- 增加 MongoDB 和 Qdrant Testcontainers 集成测试。
- 增加真实 Spring AI `ChatClient` advisor 链路测试。
- 增加用户授权记录、删除审计和数据保留策略接口。
- 增强画像冲突处理，支持显式事实替换、过期和来源追踪。
- 增加 schema migration 机制。
- 完善 Maven Central 发布配置，包括 GPG、sources、javadocs 和 release 流程。
