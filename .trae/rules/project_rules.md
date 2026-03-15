# OpenClaw 项目规则

## 项目概述

本项目是 OpenClaw - 开源个人 AI 助手项目。OpenClaw 是本地运行的开源个人 AI 助手，支持多渠道消息入口（WhatsApp、Telegram、Discord 等），使用 Browser/Exec/Web 等工具执行真实任务，并通过 Gateway 提供安全边界。

## 强制知识库引用

**重要：所有开发操作必须参考项目知识库**

本项目知识库位于 `.trae/knowledge/` 目录，包含以下核心文档：

| 文档 | 内容 |
|------|------|
| [01-overview.md](.trae/knowledge/01-overview.md) | 项目概述、核心特性、安装要求 |
| [02-architecture.md](.trae/knowledge/02-architecture.md) | 架构概览、Gateway、Agent、Channels、Tools、Memory |
| [03-cli-reference.md](.trae/knowledge/03-cli-reference.md) | CLI 命令参考、核心命令、常用场景 |
| [04-channels.md](.trae/knowledge/04-channels.md) | 渠道配置、Telegram、WhatsApp、Discord、飞书 |
| [05-providers.md](.trae/knowledge/05-providers.md) | 模型提供商配置、Anthropic、OpenAI、国产模型 |
| [06-tools.md](.trae/knowledge/06-tools.md) | 工具系统、exec、browser、web_search、message |
| [07-agent.md](.trae/knowledge/07-agent.md) | Agent 调教、工作区文件、Skills、多 Agent |
| [08-gateway.md](.trae/knowledge/08-gateway.md) | Gateway 配置、服务管理、远程访问、协议 |
| [09-troubleshooting.md](.trae/knowledge/09-troubleshooting.md) | 故障排除、常见问题、诊断命令 |
| [10-best-practices.md](.trae/knowledge/10-best-practices.md) | 最佳实践、安全、性能优化、运维 |

## 开发规则

### 1. 架构遵循

- Gateway 是中央协调器，负责消息路由、认证授权、会话管理
- Agent 通过工作区文件定义能力、记忆和交互方式
- Channels 是用户交互入口，支持多平台
- Tools 是 Agent 执行任务的能力

### 2. 配置规范

- 配置文件使用 JSON 格式
- 敏感信息使用 SecretRef 引用，禁止明文存储
- 生产环境必须启用沙箱隔离

### 3. 渠道开发

- 新增渠道必须支持私信配对机制
- 群组消息需要支持提及触发
- 必须实现消息格式规范化

### 4. 工具开发

- 工具必须有明确的权限控制
- 危险操作需要审批流程
- 支持沙箱隔离执行

### 5. 错误处理

- 使用标准错误码：NOT_LINKED、AGENT_TIMEOUT、INVALID_REQUEST、UNAVAILABLE
- 提供可重试标识和重试间隔
- 日志记录关键操作和错误

### 6. 安全要求

- 所有远程访问必须认证
- 工具执行使用沙箱隔离
- 定期进行安全审计

## 规则自动校验

本项目启用规则自动校验，在以下操作前自动检查：

- 代码提交前检查配置格式
- Gateway 启动前检查端口占用
- 渠道连接前检查认证状态
- 模型调用前检查凭证有效性

## 常用命令

```bash
# 健康检查
openclaw doctor --deep

# 查看状态
openclaw status --deep --usage

# 查看日志
openclaw logs --follow

# 安全审计
openclaw security audit --deep
```

## 相关资源

- 官方文档：https://openclawcn.com/docs/
- GitHub Issues：提交问题
- 中文社区：GitHub Discussions
