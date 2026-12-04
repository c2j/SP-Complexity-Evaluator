---
title: 架构
linkTitle: 架构
description: SP Complexity Evaluator 的分层设计——controller、service、parser、evaluator。
weight: 40
---

## 包结构 {#package-layout}

单 Maven 模块 `com.sdchat.ce:sp.complexity`(版本 1.3-SNAPSHOT),Java 17,Spring Boot 3.2.6:

```
com.sdchat.ce.sp.complexity
├── Application.java               # Spring Boot 入口
├── controller/
│   ├── ComplexityEvaluationController  # /api/complexity/* —— 6 个端点
│   └── FeedbackController              # /api/feedback/* —— 提交/列表/下载
├── service/
│   ├── ComplexityEvaluationService(Impl)  # 编排:解析 → 指标 → 评分
│   └── FeedbackService(Impl)            # 反馈持久化
├── parser/
│   ├── SqlParser / StoredProcedureParser       # 方言接口
│   ├── Oracle/Gauss/Hive {Sql,StoredProcedure}Parser   # 各方言实现
│   └── SqlParserExceptionCollector             # 容错解析,收集失败片段
├── evaluator/
│   ├── ComplexityEvaluator                     # 评分接口
│   └── Oracle/Gauss/Hive ComplexityEvaluator   # 各方言权重表
├── model/      # DTO:ComplexityMetrics、ComplexityMetricsCollection、
│               #   StoredProcedure、SqlStatement、DmlStatementMetrics、
│               #   PackageComplexityMetrics、FeedbackEntry、请求对象
├── config/     # AppConfig
└── util/       # ExcelExportUtil、SqlCommentRemover
```

## 请求流程 {#request-flow}

1. Controller 校验请求(`@Valid`、`@NotBlank`)并统一转为 UTF-8。
2. `ComplexityEvaluationService` 按请求的 `dialect` 选择 parser 与 evaluator。
3. Parser 提取 AST 级事实;`SqlParserExceptionCollector` 让评估在遇到无法解析的片段时继续(通过 metrics 上的 `hasExceptions`/`failedStatements` 暴露)。
4. Evaluator 按方言权重表计算 `overallScore` 与各因子计数。
5. 上传/批量端点在评分前合并调用方提供的权重清单(`customFunctions`、`highWeightTables`、`highWeightProcedures`),来源可以是参数或上传文件。

## 方言 {#dialects}

| 方言 | Parser | Evaluator | 说明 |
| ---- | ------ | --------- | ---- |
| `Oracle`(默认) | `OracleSqlParser`、`OracleStoredProcedureParser` | `OracleComplexityEvaluator` | 基础权重表 |
| `Gauss` | `GaussSqlParser`、`GaussStoredProcedureParser` | `GaussComplexityEvaluator` | GaussDB/openGauss 权重 |
| `Hive` | `HiveSqlParser`、`HiveStoredProcedureParser` | `HiveComplexityEvaluator` | 额外权重:LATERAL VIEW、DISTRIBUTE/CLUSTER/SORT/PARTITION BY、窗口函数 |

## 静态资源与反馈 {#static-assets-and-feedback}

`src/main/resources/static/` 提供评估 UI(`index.html`)与反馈查看页。`FeedbackController` + `FeedbackService` 持久化反馈条目,并通过 `/api/feedback/file*` 回读附件。

## 测试 {#testing}

JUnit 5 + Mockito + AssertJ(`spring-boot-starter-test`)。测试与主包一一对应位于 `src/test/java`——evaluator/parser 纯逻辑测试用真实对象加固定 fixture;controller 测试用 MockMvc/WebTestClient。**没有 CI**;`./mvnw clean package` 是完整门禁。
