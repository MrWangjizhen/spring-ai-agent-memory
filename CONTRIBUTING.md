# Contributing

感谢你考虑参与 Spring AI Agent Memory。

## 开发环境

- JDK 21
- Maven 3.9+
- Spring Boot 3.4.x
- Spring AI 1.0.0

## 本地验证

```shell
mvn test
mvn package -DskipTests
```

## 贡献原则

- 保持 starter 可插拔，不把 MongoDB、Qdrant 或具体模型作为硬依赖。
- 优先扩展接口和自动装配边界，避免侵入业务应用代码。
- 涉及用户记忆、画像、隐私和删除行为的改动必须补测试。
- 新增生产存储实现时，需要说明一致性、删除、导出和故障行为。

## Pull Request

- 说明问题背景、设计取舍和测试结果。
- 避免混入无关格式化或大规模包结构重构。
- 如果改变公开 API、配置项或默认行为，需要同步更新 README 和 `docs/`。
