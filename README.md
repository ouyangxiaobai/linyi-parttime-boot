# 临沂兼职通与岗位管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51629) · [GitHub](https://github.com/ouyangxiaobai/linyi-parttime-boot) · [Gitee](https://gitee.com/asdfasdasdfe/linyi-parttime-boot)

兼职平台按企业、职位分类和岗位组织数据。CompanyController 维护企业资料，PositionController 负责职位信息，HomeCompanyController 提供前台企业页面。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 后台登录

![后台登录](docs/1.png)

### 前台表单

![前台表单](docs/2.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE linxi CHARACTER SET utf8mb4;
USE linxi;
SOURCE schema.sql;
~~~

## 部署应用

在 [开发配置](src/main/resources/application-dev.properties) 设置数据源，按需配置测试邮箱。用 JDK 8 和 Maven 导入项目，启用 dev 环境并运行 com.yjq.lagou.App。根据启动日志确认端口。公开版已移除原站二维码。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

请勿将本机数据库口令提交到仓库。

## 功能检查

新建一家虚构企业并发布测试职位，按类别查询后核对招聘要求。下架该职位，再查看前台列表。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
javax.mail-1.5.1.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
