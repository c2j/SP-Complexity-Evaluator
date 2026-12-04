---
title: 快速上手
linkTitle: 快速上手
description: 构建服务、在 8080 端口启动,并运行第一次复杂度评估。
weight: 10
---

## 这是什么 {#what-it-is}

SP Complexity Evaluator 是一个 Spring Boot REST 服务,为 SQL 语句与存储过程计算复杂度分数。它把 SQL 解析为 AST,提取指标(表数、连接数、WHERE 条件数、子查询数、聚合函数数、CASE 表达式数、集合操作数、嵌套深度、循环层数、自定义函数调用、高权重表引用、嵌套存储过程调用),再按方言权重计算总分——支持 **Oracle**(默认)、**Gauss** 与 **Hive**。

它是纯 HTTP 服务——不连数据库,没有 MCP 服务。

## 环境要求 {#requirements}

- Java **17**
- 通过自带 wrapper `./mvnw` 使用 Maven(不要用全局 `mvn`)

## 构建与运行 {#build-and-run}

```bash
git clone https://github.com/c2j/SP-Complexity-Evaluator.git
cd SP-Complexity-Evaluator
./mvnw clean package
java -jar target/sp.complexity-*.jar
```

服务监听 **8080 端口**(`src/main/resources/application.properties` 中 `server.port=8080`),`/` 提供一个小型 Web UI,`/feedback-viewer.html` 是反馈查看页。

## 第一次评估 {#first-evaluation}

评估内联 SQL(JSON body):

```bash
curl -X POST http://localhost:8080/api/complexity/sql \
  -H 'Content-Type: application/json' \
  -d '{"sql": "SELECT * FROM orders o JOIN customers c ON o.cid = c.id WHERE o.status = ?", "dialect": "Oracle"}'
```

上传存储过程文件(multipart):

```bash
curl -X POST http://localhost:8080/api/complexity/stored-procedure/upload \
  -F 'file=@proc.sql' -F 'name=MY_PROC' -F 'schema=HR' -F 'dialect=Oracle'
```

批量评估 ZIP 包中的 SQL 文件:

```bash
curl -X POST http://localhost:8080/api/complexity/batch/upload \
  -F 'file=@batch.zip' -F 'dialect=Gauss' -F 'responseFormat=json'
```

全部端点的参数、默认值与响应结构见 [API 参考]({{< relref "api-reference" >}})。

## 方言与权重 {#dialects-and-weights}

每个方言有独立的权重表(例如子查询权重均为 3.0;Hive 额外为 `LATERAL VIEW`、`DISTRIBUTE BY`、`CLUSTER BY`、`SORT BY`、`PARTITION BY` 与窗口函数计权)。权重表记录在项目 `README.md`,实现在 `evaluator/`(`OracleComplexityEvaluator`、`GaussComplexityEvaluator`、`HiveComplexityEvaluator`)。

## 下一步 {#next-steps}

- [API 参考]({{< relref "api-reference" >}})——全部端点与参数。
- [架构]({{< relref "architecture" >}})——parser → evaluator → service 分层。
