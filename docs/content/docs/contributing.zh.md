---
title: 贡献指南
linkTitle: 贡献指南
description: 如何构建、测试并为 SP-Complexity-Evaluator 做贡献。
weight: 50
---

## 前置要求 {#prerequisites}

- Java **17**
- 所有 Maven 命令使用自带 `./mvnw`——不要用全局 `mvn`
- 只认 `pom.xml`;`pom.old` 与 `pom.xml.bak` 是残留文件,忽略

## 命令 {#commands}

```bash
./mvnw test                                    # 全量测试
./mvnw test -Dtest=GaussComplexityEvaluatorTest
./mvnw test -Dtest=GaussComplexityEvaluatorTest#evaluateStoredProcedure_WithNestedCalls
./mvnw clean package                           # 提交前门禁:编译 + 测试 + 打包
```

本仓库**没有 CI**——门禁必须本地跑完并在汇报中贴出实际结果。

## 测试约定 {#testing-conventions}

- JUnit 5 + Mockito + AssertJ。
- 现有测试名用 `方法名_场景` 风格(如 `evaluateStoredProcedure_WithNestedCalls`)——沿用,不要重命名已有测试。
- evaluator/parser 测试优先用真实对象加固定 SQL fixture,而非 mock。
- 不要为每个方言复制测试逻辑——共享 fixture 并按方言参数化。
- `script/test_from_file.sh` 是手动 curl 冒烟脚本,不是门禁。

## 仓库布局 {#repo-layout}

- `src/main/java/com/sdchat/ce/sp/complexity/`——`controller/`、`service/`、`parser/`、`evaluator/`、`model/`、`config/`、`util/`
- `src/test/java/...`——与主包一一对应的测试
- `sql_samples/`、`test_files/`、`test_zip_files/`——示例输入
- `complexity_metrics.xlsx`——指标参考表
- `docs/`——本文档站

## 约定 {#conventions}

- 按 `AGENTS.md` 的 TDD 工作流(红 → 绿 → 重构)。
- Lombok 可用于减少样板(`@Data`、`@Slf4j`),但不要用它隐藏构造器/equals 逻辑。
- 新增方言 = 新的 `SqlParser`/`StoredProcedureParser` 对加一个 `ComplexityEvaluator` 权重表——见[架构]({{< relref "architecture.zh.md" >}})。

## 延伸阅读 {#next}

- [架构]({{< relref "architecture.zh.md" >}})——分层与方言接线。
- [API 参考]({{< relref "api-reference.zh.md" >}})——HTTP 接口面。
