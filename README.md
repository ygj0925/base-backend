# Base Backend

从 Guard Find 后端提纯的通用后台管理脚手架，配套前端为 `base-frontend`。沿用 Java 17、Spring Boot 3、ContiNew Starter、MyBatis-Plus、Sa-Token、Liquibase、Maven、MySQL 和 Redis，以及原有 Controller / Service / Mapper 分层。

## 内置能力

账号、密码及验证码登录，Token 认证，用户、角色、菜单、按钮权限，部门与字典，文件上传和存储，登录与操作日志，站点、安全、登录、邮件、短信与客户端配置。系统公告、消息中心和个人中心沿用原有实现。管理员可在系统管理中为普通角色配置菜单和按钮权限。

移除了房源、预约、合同租约、发布审核、身份核验、小程序业务、即时聊天、OA 流程与 Flowable，以及独立的租户管理、开放应用、代码生成和调度插件。默认菜单只有「系统管理」一个顶层分组。

## 启动

使用 JDK 17 或兼容版本、Maven 3.9、MySQL 8 和 Redis 6.2+。先创建空数据库 `base_backend`。数据库和 Redis 的服务端口默认分别为 3306 和 6379。数据库变更由 Liquibase 在首次启动时执行。

```powershell
$env:DB_USER = 'base_admin'
$env:DB_PWD = '<数据库密码>'
mvn -B -ntp -Pfat-jar verify
java -jar guard-find-backend-api/target/guard-find-backend.jar
```

确保 `DB_USER` 在 `base_backend` 上有更新结构、读写数据的权限。通过 `DB_HOST`、`DB_PORT`、`DB_NAME`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PWD`、`REDIS_DB` 覆盖连接参数。默认开发端口为 9090，`APP_URL` 默认为 `http://localhost:9000`。空库初始账号为 `admin`，初始密码为 `admin123`，首次登录后应立即在个人中心修改。默认本地文件存储为启动目录下的 `data/file/`，对外地址可在系统配置的存储配置中修改。

也可以使用 Docker Compose。在仓库根目录运行 Maven 构建，将 `docker/.env.example` 复制为 `docker/.env` 并填写 `DB_PWD`，随后进入 `docker` 执行 `docker compose up -d --build`。Compose 使用开发配置并将端口绑定到本机。

生产环境设置 `PROFILES_ACTIVE=prod`、`APP_URL`、`DB_PWD`、`JWT_SECRET_KEY`、`FIELD_ENCRYPTION_KEY`、`RSA_PUBLIC_KEY`、`RSA_PRIVATE_KEY`，并使用同一套 RSA 公钥构建前端。RSA 配置使用 Base64 编码的 SPKI 公钥和 PKCS#8 私钥。开发配置内置了公开的本地测试密钥。邮件、短信与第三方认证使用时需配置相应的服务商。

## 数据库初始化

推荐让 Liquibase 管理全新数据库。也可直接使用下列原生 SQL，先建表后导入种子。采用手工初始化时请设置 `SPRING_LIQUIBASE_ENABLED=false`，避免应用重复插入种子。

- MySQL [建表脚本](guard-find-backend-api/src/main/resources/db/changelog/mysql/main_table.sql) · [种子数据](guard-find-backend-api/src/main/resources/db/changelog/mysql/main_data.sql)
- PostgreSQL [建表脚本](guard-find-backend-api/src/main/resources/db/changelog/postgresql/main_table.sql) · [种子数据](guard-find-backend-api/src/main/resources/db/changelog/postgresql/main_data.sql)。连接参数示例在两个 application profile 中。

```sh
mysql --default-character-set=utf8mb4 -u base_admin -p base_backend < guard-find-backend-api/src/main/resources/db/changelog/mysql/main_table.sql
mysql --default-character-set=utf8mb4 -u base_admin -p base_backend < guard-find-backend-api/src/main/resources/db/changelog/mysql/main_data.sql
```

脚本面向空库。原 Guard Find 库的数据迁移另行进行。详见 [数据库说明与提纯清单](docs/提纯清单.md)。
