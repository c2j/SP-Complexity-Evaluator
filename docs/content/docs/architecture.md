---
title: Architecture
linkTitle: Architecture
description: Layered design of the SP Complexity Evaluator — controllers, service, parsers, evaluators.
weight: 40
---

## Package layout {#package-layout}

Single Maven module `com.sdchat.ce:sp.complexity` (version 1.3-SNAPSHOT), Java 17, Spring Boot 3.2.6:

```
com.sdchat.ce.sp.complexity
├── Application.java               # Spring Boot entry point
├── controller/
│   ├── ComplexityEvaluationController  # /api/complexity/* — 6 endpoints
│   └── FeedbackController              # /api/feedback/* — submit/list/download
├── service/
│   ├── ComplexityEvaluationService(Impl)  # orchestration: parse → metrics → score
│   └── FeedbackService(Impl)            # feedback persistence
├── parser/
│   ├── SqlParser / StoredProcedureParser       # dialect interfaces
│   ├── Oracle/Gauss/Hive {Sql,StoredProcedure}Parser   # per-dialect implementations
│   └── SqlParserExceptionCollector             # tolerant parsing, collects failures
├── evaluator/
│   ├── ComplexityEvaluator                     # scoring interface
│   └── Oracle/Gauss/Hive ComplexityEvaluator   # per-dialect weight tables
├── model/      # DTOs: ComplexityMetrics, ComplexityMetricsCollection,
│               #   StoredProcedure, SqlStatement, DmlStatementMetrics,
│               #   PackageComplexityMetrics, FeedbackEntry, request objects
├── config/     # AppConfig
└── util/       # ExcelExportUtil, SqlCommentRemover
```

## Request flow {#request-flow}

1. Controller validates the request (`@Valid`, `@NotBlank`) and normalizes encoding to UTF-8.
2. `ComplexityEvaluationService` picks the parser + evaluator for the requested `dialect`.
3. Parsers extract AST-level facts; `SqlParserExceptionCollector` lets evaluation continue past unparseable fragments (surfaced via `hasExceptions`/`failedStatements` on the metrics).
4. The evaluator applies the dialect weight table to produce `overallScore` plus per-factor counts.
5. Upload/batch endpoints additionally merge caller-supplied weighting lists (`customFunctions`, `highWeightTables`, `highWeightProcedures`) from params or uploaded files before scoring.

## Dialects {#dialects}

| Dialect | Parser | Evaluator | Notes |
| ------- | ------ | --------- | ----- |
| `Oracle` (default) | `OracleSqlParser`, `OracleStoredProcedureParser` | `OracleComplexityEvaluator` | base weight table |
| `Gauss` | `GaussSqlParser`, `GaussStoredProcedureParser` | `GaussComplexityEvaluator` | GaussDB/openGauss weights |
| `Hive` | `HiveSqlParser`, `HiveStoredProcedureParser` | `HiveComplexityEvaluator` | extra weights: LATERAL VIEW, DISTRIBUTE/CLUSTER/SORT/PARTITION BY, window functions |

## Static assets and feedback {#static-assets-and-feedback}

`src/main/resources/static/` ships the evaluation UI (`index.html`) and feedback viewer. `FeedbackController` + `FeedbackService` persist feedback entries and serve their attached files back through `/api/feedback/file*`.

## Testing {#testing}

JUnit 5 + Mockito + AssertJ (`spring-boot-starter-test`). Tests mirror the main packages under `src/test/java` — evaluator/parser pure-logic tests use real objects with fixed fixtures; controller tests use MockMvc/WebTestClient. There is **no CI**; `./mvnw clean package` is the full gate.
