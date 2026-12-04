---
title: API 参考
linkTitle: API 参考
description: SP Complexity Evaluator 服务的全部 REST 端点。
weight: 20
---

以下端点均核对自 `ComplexityEvaluationController` 与 `FeedbackController`。默认端口 **8080**。

## 复杂度评估 {#complexity-evaluation}

基础路径 `/api/complexity`。`dialect` 支持:`Oracle`(默认)、`Gauss`、`Hive`。

| 方法与路径 | 请求体 / 参数 | 返回 |
| ---------- | ------------- | ---- |
| `POST /api/complexity/sql` | JSON `{"sql": "...", "dialect": "Oracle"}`——`sql` 必填,`dialect` 默认 Oracle | `ComplexityMetrics` |
| `POST /api/complexity/stored-procedure` | JSON `{"sourceCode","name","schema","dialect","customFunctions","highWeightTables","highWeightProcedures"}` | `ComplexityMetrics` |
| `POST /api/complexity/stored-procedure/upload` | multipart:`file`(必填)、`name`(必填)、`schema`(默认 `HR`)、`dialect`(默认 `Oracle`)、`customFunctions`/`customFunctionsFile`、`highWeightTables`/`highWeightTablesFile`、`highWeightProcedures`/`highWeightProceduresFile` | `ComplexityMetrics` |
| `POST /api/complexity/package-body/upload` | 与上面相同的 multipart 参数,`name` 表示包名 | `ComplexityMetricsCollection`(按包成员返回指标) |
| `POST /api/complexity/sql/upload` | multipart `file` + `dialect`(默认 `Oracle`) | `ComplexityMetrics` |
| `POST /api/complexity/batch/upload` | multipart `file`(内含 SQL 文件的 ZIP)+ `dialect`、`customFunctions(File)`、`highWeightTables(File)`、`highWeightProcedures(File)`、`responseFormat`(默认 `json`) | 逐文件结果(JSON 数组或面向 Excel 的载荷) |

说明:

- 上传类端点的权重清单既可用重复的请求参数传入,也可作为上传的文本文件(`*File` 部分,每行一项)。
- `batch/upload` 把 ZIP 解压到临时目录后逐个评估其中的 SQL 文件。
- `ComplexityMetrics` 包含各因子计数、加权 `overallScore`,解析部分失败时带 `hasExceptions`/`failedStatements`。

## 反馈 {#feedback}

基础路径 `/api/feedback`(`FeedbackController`):

| 方法与路径 | 参数 | 返回 |
| ---------- | ---- | ---- |
| `POST /api/feedback` | multipart:`feedbackType`、`contentDescription`、`dialect`、`comments`、`file`(均必填);`contactPerson`、`contactInfo`(可选) | `FeedbackEntry` |
| `GET /api/feedback` | — | `List<FeedbackEntry>` |
| `GET /api/feedback/file` | `path` | 文件文本内容 |
| `GET /api/feedback/file/download` | `path`、`filename`(可选) | 文件字节流下载 |

## 静态页面 {#static-pages}

- `GET /`——评估 UI(`static/index.html`)
- `GET /feedback-viewer.html`——反馈查看页(`static/feedback-viewer.html`)

## 错误 {#errors}

控制器方法捕获异常并对评估失败返回 `400 Bad Request`(空 body);bean 校验(`@Valid`、`@NotBlank`)对缺失必填字段产生标准 Spring `400` 响应。
