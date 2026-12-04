---
title: 发布
linkTitle: 发布
description: SP-Complexity-Evaluator 的版本方式。
weight: 200
---

## 版本 {#versioning}

项目版本号在 `pom.xml`——当前 **1.3-SNAPSHOT**(Java 17,Spring Boot 3.2.6,经 `spring-boot-starter-parent`)。没有 CI 流水线,也没有发布到 Maven 仓库的构件;服务从源码构建运行。

## 构建 {#building}

```bash
git clone https://github.com/c2j/SP-Complexity-Evaluator.git
cd SP-Complexity-Evaluator
./mvnw clean package     # 产出 target/sp.complexity-*.jar
java -jar target/sp.complexity-*.jar   # 在 8080 端口提供服务
```

配置与 API 见[快速上手]({{< relref "/docs/getting-started.zh.md" >}})。
