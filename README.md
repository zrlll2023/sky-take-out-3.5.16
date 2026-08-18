# 苍穹外卖（后端） · sky-take-out

[![Java](https://img.shields.io/badge/Java-17-blue)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.16-brightgreen)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-3.6%2B-C71A36)](https://maven.apache.org/)

## 项目简介

黑马程序员Java项目实战《苍穹外卖》，最适合新手的SpringBoot+SSM的企业级Java项目实战。

## 技术栈

| 类别 | 技术 | 版本 |
| ---- | ---- | ---- |
| 基础框架 | Spring Boot | 3.5.16 |
| 语言 | Java | 17 |
| 构建工具 | Maven | 3.6+ |
| ORM | MyBatis | 3.0.5 |
| 数据库 | MySQL + Druid 连接池 | — |
| 缓存 | Redis (Spring Data Redis) | — |
| 认证 | JWT (JJWT) | 0.12.6 |
| 接口文档 | Knife4j (springdoc-openapi) | 4.5.0 |
| 工具库 | Lombok / Fastjson / commons-lang | — |
| 其他 | AspectJ、POI、阿里云 OSS、微信支付 | — |

## 升级说明

本项目由GPT5.6-Sol升级，主要变化如下。

### 依赖与框架升级

| 依赖 | 初始版本 | 当前版本 | 说明 |
| ---- | -------- | -------- | ---- |
| Spring Boot | 2.7.3 | 3.5.16 | 升级至 Spring Boot 3，`javax` 命名空间全面迁移至 `jakarta` |
| Java | 8 | 17 | 适配 Spring Boot 3 的最低要求 |
| MyBatis | 2.2.0 | 3.0.5 | 适配 Spring Boot 3 |
| Druid | 1.2.1 | 1.2.23 | 改用 `druid-spring-boot-3-starter` |
| Knife4j | 3.0.2 | 4.5.0 | 改用 OpenAPI3 的 `knife4j-openapi3-jakarta-spring-boot-starter` |
| JJWT | 0.9.1（单包） | 0.12.6 | 拆分为 `jjwt-api` / `jjwt-impl` / `jjwt-jackson` |
| AspectJ | 1.9.4 | 1.9.24 | 版本升级 |
| Lombok | 1.18.20 | 1.18.38 | 版本升级 |
| 新增 | — | springdoc-openapi、swagger-annotations-jakarta | 支撑 Knife4j 4.x |
| 新增 | — | Redis / Cache / WebSocket starter | 为后续业务模块预留 |
| 移除 | PageHelper 1.3.0 | — | 分页逻辑改由 MyBatis 自行实现 |
| 移除 | jaxb-api 2.3.1 | — | Spring Boot 3 已内置对应能力 |

### 代码与工程结构升级

初始工程为空骨架（各模块仅有 `pom.xml`，无源码、配置与 SQL），现已补齐：

- 完整分层代码：controller / service / mapper / config / interceptor / handler
- 员工登录 / 退出接口（`POST /admin/employee/login`、`POST /admin/employee/logout`）
- JWT 令牌签发与校验拦截器、全局异常处理与统一返回结果 `Result` / `PageResult`
- Knife4j OpenAPI 文档配置
- 数据库脚本 `sql/sky.sql`（全套表结构与初始数据）
- `application.yml` / `application-dev.yml` 配置
- 完善的 `.gitignore`（排除构建产物、IDE 文件与本地敏感配置）

## 项目结构

```
sky-take-out
├── sky-common   # 公共模块：常量、枚举、异常、工具类、通用返回结果
├── sky-pojo     # 数据模型：entity / dto / vo
├── sky-server   # 业务服务：controller / service / mapper / config
├── sql          # 数据库初始化脚本
└── pom.xml      # 父工程，统一依赖与版本管理
```

## 快速开始

### 环境要求

- JDK 17+
- Maven 3.6+
- MySQL 8.0+（本地需可连接）
- Redis（可选，业务模块接入后需要）

### 1. 获取代码

```bash
git clone <你的仓库地址>
cd sky-take-out
```

> 如果这是由模板生成的仓库，克隆后请先按 [使用本仓库作为模板](#使用本仓库作为模板) 一节完成个性化配置。

### 2. 初始化数据库

执行 `sql/sky.sql`，会创建数据库 `sky_take_out` 并导入全部表结构与初始数据：

```bash
mysql -u root -p < sql/sky.sql
```

### 3. 修改数据库配置

编辑 `sky-server/src/main/resources/application-dev.yml`：

```yaml
sky:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    host: localhost
    port: 3306
    database: sky_take_out
    username: root
    password: root   # 改成你自己的密码
```

### 4. 启动项目

```bash
mvn clean install
mvn -pl sky-server spring-boot:run
```

启动成功后，服务默认运行在 `http://localhost:8080`。

## 接口文档

项目已集成 Knife4j，启动后访问：

```
http://localhost:8080/doc.html
```

## 配置说明

| 配置项 | 位置 | 说明 |
| ------ | ---- | ---- |
| 服务端口 | `application.yml` | 默认 `8080` |
| 数据库连接 | `application-dev.yml` | 通过 `${sky.datasource.*}` 注入 |
| JWT 密钥 / 有效期 | `application.yml` 的 `sky.jwt` | 开发环境至少 32 字节的 HS256 密钥，生产环境请通过外部配置注入 |
| MyBatis 映射 | `application.yml` | 扫描 `classpath:mapper/*.xml`，开启驼峰命名 |

> 生产环境请勿提交真实密钥与数据库密码，建议使用环境变量或 `application-local.yml`（已在 `.gitignore` 中忽略）覆盖敏感配置。

## 使用本仓库作为模板

1. 在 GitHub 仓库页面点击 **Use this template** 创建新仓库；
2. 克隆后按需重命名工程与包名：
   - 父工程 `groupId` / `artifactId`（`pom.xml` 及各模块 `pom.xml`）
   - 包名 `com.sky` 及目录结构
   - 数据库名、JWT 密钥等配置
3. 删除不需要的示例代码，保留分层骨架开始新项目。

## License

尚未选择开源协议。若作为公开模板发布，建议在根目录补充 `LICENSE` 文件。
