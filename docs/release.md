# Release Guide

本文档记录发布到 GitHub 和 Maven Central 的流程。

## 前置条件

- 已在 Maven Central Publisher Portal 验证 namespace：`io.github.mrwangjizhen`。
- 已创建 GitHub 仓库：`https://github.com/MrWangjizhen/spring-ai-agent-memory`。
- 已准备 GPG key，并将 public key 发布到常见 keyserver。
- GitHub Secrets 已配置：
  - `CENTRAL_USERNAME`
  - `CENTRAL_PASSWORD`
  - `GPG_PRIVATE_KEY`
  - `GPG_PASSPHRASE`

## 本地发布前检查

```shell
mvn test
mvn package -DskipTests
mvn verify -P release
```

`mvn verify -P release` 应生成：

- `.jar`
- `.pom`
- `-sources.jar`
- `-javadoc.jar`
- 对应 `.asc` 签名文件

## 版本规则

- alpha 版本：`0.1.0-alpha.1`
- 修复版本：`0.1.0-alpha.2`
- 不建议在 API 稳定前发布 `1.0.0`

Maven Central 已发布版本不可覆盖。如果发现问题，必须发布新版本。

## GitHub Tag 发布

```shell
git tag v0.1.0-alpha.1
git push origin v0.1.0-alpha.1
```

推送 tag 后，`.github/workflows/release.yml` 会执行：

```shell
mvn -B -P release,central-publish deploy
```

`release` profile 负责 sources、javadocs 和 GPG 签名；`central-publish` profile 负责上传到 Maven Central Portal。Central Publishing 插件默认 `autoPublish=false`，部署完成后需要在 Maven Central Portal 中人工检查并发布。

## 失败处理

- 如果构建失败，修复后重新打新 tag，例如 `v0.1.0-alpha.2`。
- 如果 Central deployment 已创建但未发布，可在 Portal 中 drop。
- 如果版本已经发布，不要尝试覆盖，发布下一个版本。
