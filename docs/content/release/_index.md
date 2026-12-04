---
title: Releases
linkTitle: Releases
description: How SP-Complexity-Evaluator is versioned.
weight: 200
---

## Versioning {#versioning}

The project version lives in `pom.xml` — currently **1.3-SNAPSHOT** (Java 17, Spring Boot 3.2.6 via `spring-boot-starter-parent`). There is no CI pipeline and no published Maven artifact; the service is built and run from source.

## Building {#building}

```bash
git clone https://github.com/c2j/SP-Complexity-Evaluator.git
cd SP-Complexity-Evaluator
./mvnw clean package     # produces target/sp.complexity-*.jar
java -jar target/sp.complexity-*.jar   # serves on port 8080
```

See [Getting started]({{< relref "/docs/getting-started.md" >}}) for configuration and the API surface.
