# TODO List - 校园二手交易和交流论坛系统

## 环境配置

- [ ] 安装 JDK 1.8+
- [ ] 安装 MySQL 5.7+
- [ ] 安装 Redis
- [ ] 安装 Node.js
- [ ] 安装 Maven

## 数据库配置

- [ ] 创建数据库并导入 SQL 文件
- [ ] 修改 `application.yml` 中的数据库连接配置
- [ ] 修改 `application.yml` 中的 Redis 配置
- [ ] 修改 `application.yml` 中的文件路径配置

## 后端启动 (stucompla-rear2-feature-v0.0.1)

- [ ] 使用 IDEA/Eclipse 导入后端项目
- [ ] 执行 `maven clean`
- [ ] 执行 `maven install`
- [ ] 启动 Spring Boot 应用

## 前端启动

### 用户前端 (stucompla-front-feature-v0.0.1)

- [ ] 执行 `npm install` 安装依赖
- [ ] 执行 `npm run dev` 启动开发服务器
- [ ] 访问 http://localhost:8080/

### 管理后台 (admin)

- [ ] 执行 `npm install` 安装依赖
- [ ] 执行 `npm run dev` 启动开发服务器
- [ ] 访问 http://localhost:9528/

## 功能测试

### 用户端功能

- [ ] 校园交流论坛：发帖、查看、评论、修改、删除、收藏
- [ ] 表白墙：申请上墙、查看表白贴
- [ ] 二手交易：搜索商品、购买商品、发布闲置商品
- [ ] 个人中心：我的帖子、我的回复、我的收藏、我的墙列表、我的二手商品、订单管理

### 管理端功能

- [ ] 首页统计：商品、帖子、用户、表白墙、订单、评论数据
- [ ] 人员管理：用户管理、管理员管理
- [ ] 帖子管理：查看、删除、导出帖子
- [ ] 评论管理：查看、删除评论
- [ ] 表白墙管理：表白墙审核
- [ ] 二手交易管理：商品管理、订单管理

## 测试账号

- 用户账号：test1 / 123456
- 管理员账号：xzj4 / 123456
