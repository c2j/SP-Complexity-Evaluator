---
title: Contributing
linkTitle: Contributing
description: How to build, test, and contribute to SP-Complexity-Evaluator.
weight: 50
---

## Prerequisites {#prerequisites}

- Java **17**
- Use the bundled `./mvnw` wrapper for all Maven commands — not a global `mvn`
- Only `pom.xml` is authoritative; `pom.old` and `pom.xml.bak` are leftovers — ignore them

## Commands {#commands}

```bash
./mvnw test                                    # full test suite
./mvnw test -Dtest=GaussComplexityEvaluatorTest
./mvnw test -Dtest=GaussComplexityEvaluatorTest#evaluateStoredProcedure_WithNestedCalls
./mvnw clean package                           # pre-commit gate: compile + test + package
```

There is **no CI** in this repository — run the gates locally and report actual results.

## Testing conventions {#testing-conventions}

- JUnit 5 + Mockito + AssertJ.
- Existing test names use the `方法名_场景` style (e.g. `evaluateStoredProcedure_WithNestedCalls`) — follow it; do not rename existing tests.
- evaluator/parser tests prefer real objects with fixed SQL fixtures over mocks.
- Don't duplicate per-dialect test logic — share fixtures and parameterize by dialect.
- `script/test_from_file.sh` is a manual curl smoke script, not a gate.

## Repository layout {#repo-layout}

- `src/main/java/com/sdchat/ce/sp/complexity/` — `controller/`, `service/`, `parser/`, `evaluator/`, `model/`, `config/`, `util/`
- `src/test/java/...` — tests mirroring main packages
- `sql_samples/`, `test_files/`, `test_zip_files/` — sample inputs
- `complexity_metrics.xlsx` — metric reference spreadsheet
- `docs/` — this documentation site

## Conventions {#conventions}

- TDD workflow per `AGENTS.md` (red → green → refactor).
- Lombok is fine for boilerplate (`@Data`, `@Slf4j`) but not to hide constructors/equals logic.
- Adding a dialect means a new `SqlParser`/`StoredProcedureParser` pair plus a `ComplexityEvaluator` weight table — see [Architecture]({{< relref "architecture" >}}).

## Where to go next {#next}

- [Architecture]({{< relref "architecture" >}}) — layers and dialect wiring.
- [API reference]({{< relref "api-reference" >}}) — the HTTP surface.
