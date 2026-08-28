# Changelog

## 0.1.0-alpha.1

- 初始化 Spring AI Agent Memory 多模块工程。
- 提供 `AgentMemoryAdvisor` 非侵入式 ChatClient 接入。
- 支持用户画像、长期记忆、记忆路由、记忆抽取、隐私过滤和上下文构建。
- 提供内存存储、MongoDB 用户画像存储、Qdrant 长期记忆存储。
- 新增 `LongTermMemoryIndex`，支持 metadata 查询、导出和精确删除。
- 增加 Spring Boot 自动装配和配置元数据。
