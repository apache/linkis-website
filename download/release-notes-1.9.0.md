---
title: Release Notes 1.9.0
sidebar_position: 85
---

Linkis 1.9.0 is a new release after Linkis 1.8.0, which mainly focuses on security hardening, authorization improvements and engine capability enhancements. This release upgrades the session ticket cipher from DES to AES-256-GCM, hardens the authorization checks of BML, UDF and configuration endpoints, completes the fix for CVE-2023-49566 on non-MySQL JDBC drivers, and blocks JDBC URL-option injection. Meanwhile, Eureka authentication, S3 schema recognition, Spark driver-side parameter configuration, engine version display on the management console and task diagnosis capabilities are introduced, and a large number of dependency upgrades and bug fixes are included.

Main features include:

- Support Eureka authentication for service discovery
- Support S3 schema in storage path recognition and validation
- Support configuring Spark driver parameters on the driver side
- Support displaying engine versions on the management console
- Support ResultSet field processing, engine switching and task diagnosis
- Support configurable validation query for different database types in JDBC engine
- Map NUMERIC columns to decimal in EC-JDBC
- Support parameter values containing spaces when submitting tasks
- Fixed security vulnerability: upgraded session ticket cipher from DES to AES-256-GCM
- Fixed security vulnerability: added source IP validation and server-side session map check for ignore-timeout fallback in session ticket auth
- Fixed security vulnerability: removed default wds.linkis.crypt.key and fail-closed on insecure values
- Fixed security vulnerability: hardened authorization checks in BML, UDF and configuration endpoints
- Fixed security vulnerability: blocked JDBC URL-option injection via instance/database field and completed CVE-2023-49566 fix for non-MySQL JDBC drivers
- Fixed security vulnerability: fixed JDBC URL encoding bypass and unsafe deserialization, and fixed password leak in HiveUtils

Abbreviations:

- COMMON: linkis-commons
- ENTRANCE: linkis-entrance
- EC: linkis-engineconn
- ECM: linkis-engineconn-manager
- ECP: linkis-engineconn-plugin
- DMS: linkis-datasource-manager
- MDS: linkis-metadata-query-service
- LM: linkis-log-manager (monitor)
- PS: linkis-public-service (publicservice)
- PE: linkis-public-enhancements
- RPC: linkis-rpc
- CG: linkis-computation-governance
- DEPLOY: linkis-deploy
- WEB: linkis-web
- GATEWAY: linkis-service-gateway
- EP: linkis-engineplugin
- ORCHESTRATOR: linkis-orchestrator (scheduler)
- CLIENT: linkis-client

## New Features

- Support Eureka authentication for service discovery
- Support S3 schema in storage path recognition and validation
- Support configuring Spark driver parameters on the driver side
- Support displaying engine versions on the management console
- Support ResultSet field processing, engine switching and task diagnosis
- Support configurable validation query for different database types in JDBC engine
- Map NUMERIC columns to decimal in EC-JDBC
- Support parameter values containing spaces when submitting tasks

## Enhancements

- Upgrade a large number of front-end and back-end dependencies via Dependabot, including axios, lodash, qs, vite, kafka-clients (3.7.1), zookeeper (3.9.4), thymeleaf, commons-compress (1.26.0), commons-lang3 (3.18.0) and more
- Disable SparkMeasure feature by default
- Optimize the monitor module
- Replace the absolute path of CLASSPATH with a variable in engineConnExec.sh
- Restore master branch protection and restrict trigger push branch for GitHub Workflow
- Add Dependabot ignore rules for Flink shims modules

## Bug Fixes

- Fixed security vulnerability: upgraded session ticket cipher from DES to AES-256-GCM
- Fixed security vulnerability: added source IP validation and server-side session map check for ignore-timeout fallback in session ticket auth
- Fixed security vulnerability: removed default wds.linkis.crypt.key and fail-closed on insecure values
- Fixed security vulnerability: hardened authorization checks in BML, UDF and configuration endpoints
- Fixed security vulnerability: blocked JDBC URL-option injection via instance/database field and completed CVE-2023-49566 fix for non-MySQL JDBC drivers
- Fixed security vulnerability: fixed JDBC URL encoding bypass and unsafe deserialization, and fixed password leak in HiveUtils
- Fixed the issue that Eureka module broke the master build
- Fixed Spring Boot 2.7 deployment compatibility and transitive dependency issues
- Fixed DB2 schema query using invalid command instead of correct SQL
- Fixed the exception of loading init_sql when StarRocks task retries
- Fixed Kafka datasource fixerror and Hive concurrent mode load UDF error
- Fixed split sql concatenated limit exceptions by semicolon
- Fixed the issue that script variable replaces a number exceeding Long type value and converts it to scientific notation

## Acknowledgements

Thanks to the community contributors who made this release possible. The Linkis 1.9.0 release couldn't have happened without the continuous contributions, review and testing from the community. Thanks to all contributors who submitted issues, pull requests, reviews and feedback.
