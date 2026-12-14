@kne/fastify-signature 是一个用于 Fastify 框架的签名验证插件。它提供了一套完整的 API 密钥管理和签名验证系统，帮助开发者轻松实现
API 的安全访问控制。

### 主要功能

> **MCP**：本包全部 HTTP 接口 schema 带 `'x-mcp-deny': true`，配合 `@kne/fastify-mcp` 不进入 MCP catalog / allowlist；导出 `withMcpDeny`。

1. **密钥管理**
    - 创建和管理 API 密钥（appId 和 secretKey）
    - 支持密钥状态管理（启用/禁用）
    - 提供密钥描述和最后访问时间记录

2. **签名验证**
    - 实现请求签名验证机制
    - 支持时间戳验证，防止重放攻击
    - 提供灵活的签名算法配置

3. **用户关联**
    - 支持将密钥与特定用户关联
    - 提供用户级别的密钥管理

### 技术架构

项目采用典型的 MVC 架构：

- **Models**: 定义数据模型，包括密钥管理相关的数据结构
- **Services**: 实现核心业务逻辑，包括密钥管理和签名验证
- **Controllers**: 处理 HTTP 请求，提供 RESTful API 接口

### 依赖项

- @kne/fastify-namespace: 用于组织和管理代码结构
- @kne/fastify-sequelize: 提供数据库操作支持

### 数据模型

#### Secret Model

主要字段：

- secretKey: 密钥字符串
- description: 密钥描述
- lastVisitedAt: 最后访问时间
- status: 密钥状态（0：开启，1：禁用）
- userId: 关联用户ID

### 使用场景

1. API 安全访问控制
2. 第三方应用接入认证
3. 微服务间的安全通信
4. 开放平台 API 管理

### 安全特性

1. 密钥管理安全
    - 支持密钥状态控制
    - 记录密钥使用情况

2. 请求验证安全
    - 时间戳验证
    - 签名算法保护
    - 防重放攻击
