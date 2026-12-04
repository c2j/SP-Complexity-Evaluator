---
title: Getting started
linkTitle: Getting started
description: Build the service, start it on port 8080, and run your first complexity evaluation.
weight: 10
---

## What it is {#what-it-is}

SP Complexity Evaluator is a Spring Boot REST service that scores the complexity of SQL statements and stored procedures. It parses SQL into an AST, extracts metrics (tables, joins, WHERE conditions, subqueries, aggregates, CASE expressions, set operations, nesting depth, loops, custom-function calls, high-weight table references, nested procedure calls), and computes a weighted score per dialect — **Oracle** (default), **Gauss**, and **Hive**.

It is a plain HTTP service — no database connection, no MCP server.

## Requirements {#requirements}

- Java **17**
- Maven via the bundled wrapper `./mvnw` (do not use a global `mvn`)

## Build and run {#build-and-run}

```bash
git clone https://github.com/c2j/SP-Complexity-Evaluator.git
cd SP-Complexity-Evaluator
./mvnw clean package
java -jar target/sp.complexity-*.jar
```

The service listens on **port 8080** (`server.port=8080` in `src/main/resources/application.properties`) and serves a small web UI at `/` plus a feedback viewer at `/feedback-viewer.html`.

## First evaluation {#first-evaluation}

Evaluate inline SQL (JSON body):

```bash
curl -X POST http://localhost:8080/api/complexity/sql \
  -H 'Content-Type: application/json' \
  -d '{"sql": "SELECT * FROM orders o JOIN customers c ON o.cid = c.id WHERE o.status = ?", "dialect": "Oracle"}'
```

Upload a stored-procedure file (multipart):

```bash
curl -X POST http://localhost:8080/api/complexity/stored-procedure/upload \
  -F 'file=@proc.sql' -F 'name=MY_PROC' -F 'schema=HR' -F 'dialect=Oracle'
```

Batch-evaluate a ZIP of SQL files:

```bash
curl -X POST http://localhost:8080/api/complexity/batch/upload \
  -F 'file=@batch.zip' -F 'dialect=Gauss' -F 'responseFormat=json'
```

Full endpoint details — parameters, defaults, response shapes — are in the [API reference]({{< relref "api-reference" >}}).

## Dialects and weights {#dialects-and-weights}

Each dialect has its own weight table (e.g. subqueries weigh 3.0 everywhere; Hive adds weights for `LATERAL VIEW`, `DISTRIBUTE BY`, `CLUSTER BY`, `SORT BY`, `PARTITION BY`, and window functions). The weight tables are documented in the project `README.md` and implemented in `evaluator/` (`OracleComplexityEvaluator`, `GaussComplexityEvaluator`, `HiveComplexityEvaluator`).

## Next steps {#next-steps}

- [API reference]({{< relref "api-reference" >}}) — every endpoint and parameter.
- [Architecture]({{< relref "architecture" >}}) — parser → evaluator → service layering.
