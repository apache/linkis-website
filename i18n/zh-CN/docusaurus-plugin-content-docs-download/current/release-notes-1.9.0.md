---
title: Release Notes 1.9.0
sidebar_position: 85
---

Linkis 1.9.0 是 Linkis 1.8.0 之后的新版本，本版本主要聚焦于安全加固、鉴权完善与引擎能力增强。本版本将会话票据加密算法由 DES 升级为 AES-256-GCM，加固了 BML、UDF 与配置接口的鉴权检查，完成了 CVE-2023-49566 在非 MySQL JDBC 驱动上的修复，并阻断了 JDBC URL-option 注入。同时引入了 Eureka 认证、S3 schema 识别、Spark driver 端参数配置、管理台引擎版本展示与任务诊断等能力，并包含大量依赖升级与缺陷修复。

主要特性包括：

- 服务发现支持 Eureka 认证
- 存储路径识别与校验支持 S3 schema
- 支持设置 Spark driver 参数到 driver 端
- 管理台支持展示引擎版本
- 支持 ResultSet 字段处理、引擎切换与任务诊断
- JDBC 引擎支持针对不同数据库类型配置 validation query
- EC-JDBC 将 NUMERIC 列映射为 decimal
- 任务提交时参数值支持包含空格
- 修复安全漏洞：会话票据加密算法由 DES 升级为 AES-256-GCM
- 修复安全漏洞：会话票据认证 ignore-timeout 回退路径增加源 IP 校验与服务端 session map 校验
- 修复安全漏洞：移除默认 wds.linkis.crypt.key，对不安全值 fail-closed
- 修复安全漏洞：加固 BML、UDF 与配置接口的鉴权检查
- 修复安全漏洞：阻断通过 instance/database 字段的 JDBC URL-option 注入，并完成 CVE-2023-49566 对非 MySQL JDBC 驱动的修复
- 修复安全漏洞：修复 JDBC URL 编码绕过与不安全反序列化，修复 HiveUtils 密码泄露

缩写对照：

- COMMON: linkis-commons
- ENTRANCE: linkis-entrance
- EC: linkis-engineconn
- ECM: linkis-engineconn-manager
- ECP: linkis-engineconn-plugin
- DMS: linkis-datasource-manager
- MDS: linkis-metadata-query-service
- LM: linkis-log-manager（监控）
- PS: linkis-public-service（公共服务）
- PE: linkis-public-enhancements
- RPC: linkis-rpc
- CG: linkis-computation-governance
- DEPLOY: linkis-deploy
- WEB: linkis-web
- GATEWAY: linkis-service-gateway
- EP: linkis-engineplugin
- ORCHESTRATOR: linkis-orchestrator（调度编排）
- CLIENT: linkis-client

## 新特性

- 服务发现支持 Eureka 认证
- 存储路径识别与校验支持 S3 schema
- 支持设置 Spark driver 参数到 driver 端
- 管理台支持展示引擎版本
- 支持 ResultSet 字段处理、引擎切换与任务诊断
- JDBC 引擎支持针对不同数据库类型配置 validation query
- EC-JDBC 将 NUMERIC 列映射为 decimal
- 任务提交时参数值支持包含空格

## 增强

- 通过 Dependabot 升级大量前后端依赖，包括 axios、lodash、qs、vite、kafka-clients（3.7.1）、zookeeper（3.9.4）、thymeleaf、commons-compress（1.26.0）、commons-lang3（3.18.0）等
- SparkMeasure 特性默认关闭
- 优化监控模块
- engineConnExec.sh 中 CLASSPATH 绝对路径替换为变量
- 恢复 master 分支保护，并限制 GitHub Workflow 触发推送分支
- 新增 Dependabot ignore 规则（Flink shims 模块）

## 缺陷修复

- 修复安全漏洞：会话票据加密算法由 DES 升级为 AES-256-GCM
- 修复安全漏洞：会话票据认证 ignore-timeout 回退路径增加源 IP 校验与服务端 session map 校验
- 修复安全漏洞：移除默认 wds.linkis.crypt.key，对不安全值 fail-closed
- 修复安全漏洞：加固 BML、UDF 与配置接口的鉴权检查
- 修复安全漏洞：阻断通过 instance/database 字段的 JDBC URL-option 注入，并完成 CVE-2023-49566 对非 MySQL JDBC 驱动的修复
- 修复安全漏洞：修复 JDBC URL 编码绕过与不安全反序列化，修复 HiveUtils 密码泄露
- 修复 Eureka 模块导致 master 构建失败的问题
- 修复 Spring Boot 2.7 部署兼容性与传递依赖问题
- 修复 DB2 schema 查询使用无效命令而非正确 SQL 的问题
- 修复 StarRocks 任务重试导致加载 init_sql 异常的问题
- 修复 Kafka 数据源 fixerror 与 Hive 并发模式加载 UDF 报错
- 修复 split sql 分号拼接 limit 异常
- 修复脚本变量替换超出 Long 类型值转为科学计数法的问题

## 致谢

感谢为本次发布做出贡献的社区开发者。Linkis 1.9.0 的发布离不开社区持续的代码贡献、评审与测试。感谢所有提交 issue、pull request、评审与反馈的贡献者。
