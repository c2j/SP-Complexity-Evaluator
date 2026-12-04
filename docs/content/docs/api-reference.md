---
title: API reference
linkTitle: API reference
description: Every REST endpoint of the SP Complexity Evaluator service.
weight: 20
---

All endpoints verified against `ComplexityEvaluationController` and `FeedbackController`. Default port **8080**.

## Complexity evaluation {#complexity-evaluation}

Base path `/api/complexity`. Supported `dialect` values: `Oracle` (default), `Gauss`, `Hive`.

| Method & path | Body / params | Returns |
| ------------- | ------------- | ------- |
| `POST /api/complexity/sql` | JSON `{"sql": "...", "dialect": "Oracle"}` — `sql` required, `dialect` defaults to Oracle | `ComplexityMetrics` |
| `POST /api/complexity/stored-procedure` | JSON `{"sourceCode","name","schema","dialect","customFunctions","highWeightTables","highWeightProcedures"}` | `ComplexityMetrics` |
| `POST /api/complexity/stored-procedure/upload` | multipart: `file` (required), `name` (required), `schema` (default `HR`), `dialect` (default `Oracle`), `customFunctions` / `customFunctionsFile`, `highWeightTables` / `highWeightTablesFile`, `highWeightProcedures` / `highWeightProceduresFile` | `ComplexityMetrics` |
| `POST /api/complexity/package-body/upload` | same multipart params as above plus `packageName` (as `name`) | `ComplexityMetricsCollection` (per-package-member metrics) |
| `POST /api/complexity/sql/upload` | multipart `file` + `dialect` (default `Oracle`) | `ComplexityMetrics` |
| `POST /api/complexity/batch/upload` | multipart `file` (ZIP of SQL files) + `dialect`, `customFunctions(File)`, `highWeightTables(File)`, `highWeightProcedures(File)`, `responseFormat` (default `json`) | per-file results (JSON array or Excel-oriented payload) |

Notes:

- Upload variants accept the weighting lists either as repeated request params **or** as uploaded text files (`*File` parts, one entry per line).
- `batch/upload` extracts the ZIP to a temp dir and evaluates each contained SQL file.
- `ComplexityMetrics` carries the per-factor counts, the weighted `overallScore`, and `hasExceptions`/`failedStatements` when parsing partially fails.

## Feedback {#feedback}

Base path `/api/feedback` (`FeedbackController`):

| Method & path | Params | Returns |
| ------------- | ------ | ------- |
| `POST /api/feedback` | multipart: `feedbackType`, `contentDescription`, `dialect`, `comments`, `file` (all required); `contactPerson`, `contactInfo` (optional) | `FeedbackEntry` |
| `GET /api/feedback` | — | `List<FeedbackEntry>` |
| `GET /api/feedback/file` | `path` | file content as text |
| `GET /api/feedback/file/download` | `path`, `filename` (optional) | file bytes for download |

## Static pages {#static-pages}

- `GET /` — evaluation UI (`static/index.html`)
- `GET /feedback-viewer.html` — feedback viewer (`static/feedback-viewer.html`)

## Errors {#errors}

Controller methods catch exceptions and return `400 Bad Request` (empty body) for evaluation failures; bean validation (`@Valid`, `@NotBlank`) produces standard Spring `400` responses for missing required fields.
