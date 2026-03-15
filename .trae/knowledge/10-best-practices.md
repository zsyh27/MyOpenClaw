# OpenClaw 最佳实践

## 安全最佳实践

### 1. 密钥管理

使用 SecretRef 替代明文配置：

```json
{
  "env": {
    "ANTHROPIC_API_KEY": {
      "secretRef": "anthropic-api-key"
    }
  }
}
```

### 2. 沙箱隔离

生产环境务必启用工具沙箱：

```json
{
  "sandbox": {
    "enabled": true,
    "type": "docker",
    "allowNetwork": false,
    "filesystem": {
      "readonly": ["/etc", "/usr"],
      "writeable": ["~/workspace"]
    }
  }
}
```

### 3. Gateway 认证

即使在本地也建议配置 token：

```json
{
  "gateway": {
    "auth": {
      "token": "your-secure-random-token"
    }
  }
}
```

### 4. 访问控制

使用允许列表限制访问：

```json
{
  "channels": {
    "telegram": {
      "dmPolicy": "allowlist",
      "allowFrom": ["123456789"],
      "groupPolicy": "allowlist",
      "groupAllowFrom": ["123456789"]
    }
  }
}
```

## 性能优化

### 1. 提示缓存（Anthropic）

```json
{
  "agents": {
    "defaults": {
      "models": {
        "anthropic/claude-opus-4-5": {
          "params": { "cacheRetention": "long" }
        }
      }
    }
  }
}
```

### 2. 会话压缩

```json
{
  "session": {
    "compaction": {
      "enabled": true,
      "threshold": 100
    }
  }
}
```

### 3. 记忆管理

定期清理过期记忆：

```bash
openclaw memory clean --before 30d
```

### 4. 模型选择

根据任务选择合适的模型：

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-5",
        "fallbacks": ["openai/gpt-4"]
      }
    },
    "list": [
      {
        "id": "quick-tasks",
        "model": "anthropic/claude-3-haiku"
      }
    ]
  }
}
```

## 运维最佳实践

### 1. 日志监控

配置适当的日志级别：

```json
{
  "logging": {
    "level": "info",
    "file": {
      "enabled": true,
      "maxSize": "100MB",
      "maxFiles": 10
    }
  }
}
```

### 2. 定期备份

```bash
# 手动备份
openclaw backup

# 定时备份（cron）
openclaw cron add --name daily-backup --cron "0 2 * * *" --system-event "backup"
```

### 3. 健康检查

定期运行健康检查：

```bash
openclaw doctor --deep
openclaw security audit
```

### 4. 服务监控

使用 systemd/launchd 保持服务运行：

```bash
openclaw gateway install
```

## 开发最佳实践

### 1. 使用 Dev 模式

开发和测试时使用隔离环境：

```bash
openclaw --dev setup
openclaw --dev gateway
```

### 2. 版本控制

将工作区配置纳入版本控制：

```bash
cd ~/.openclaw/workspace
git init
git add .
git commit -m "Initial workspace config"
```

### 3. 模块化 Skills

一个技能专注一个功能：

```
skills/
├── search.md        # 网络搜索
├── summarize.md     # 内容摘要
├── code-review.md   # 代码审查
└── git-helper.md    # Git 操作
```

### 4. 渐进式配置

从简单开始，逐步增加复杂度：

1. 先定义 IDENTITY
2. 再配置 TOOLS
3. 然后添加 SKILLS
4. 最后配置 MEMORY 和 HEARTBEAT

## 多用户/多 Agent 场景

### 1. 智能体隔离

```json
{
  "agents": {
    "list": [
      {
        "id": "personal",
        "workspace": "~/.openclaw/workspace-personal",
        "bindings": [
          { "channel": "telegram", "accountId": "personal" }
        ]
      },
      {
        "id": "work",
        "workspace": "~/.openclaw/workspace-work",
        "bindings": [
          { "channel": "telegram", "accountId": "work" }
        ]
      }
    ]
  }
}
```

### 2. 工具权限分离

```json
{
  "agents": {
    "list": [
      {
        "id": "support",
        "tools": {
          "profile": "messaging",
          "deny": ["exec", "process"]
        }
      }
    ]
  }
}
```

### 3. 模型资源分配

```json
{
  "agents": {
    "list": [
      {
        "id": "research",
        "model": "anthropic/claude-opus-4-5"
      },
      {
        "id": "quick-tasks",
        "model": "anthropic/claude-3-haiku"
      }
    ]
  }
}
```

## 远程部署

### 1. 使用 Tailscale

```bash
openclaw gateway --tailscale serve
```

### 2. 内网穿透

使用 frp 或 ngrok 进行内网穿透。

### 3. Docker 部署

```dockerfile
FROM node:22
RUN npm install -g @openclaw/cli
COPY openclaw.json /root/.openclaw/
CMD ["openclaw", "gateway"]
```

## 常见陷阱

### 新手常踩的坑

| 坑点 | 解决方案 |
|------|----------|
| Gateway 无法启动 | 检查端口占用：`openclaw doctor` |
| 渠道收不到消息 | 确认渠道已启用且账号已配对 |
| 模型调用失败 | 先用 `openclaw models status --probe` 排查 |
| 远程连接被拒绝 | 检查 Gateway 认证配置 |

### 进阶用户注意

- **密钥管理**: 使用 SecretRef 替代明文配置
- **沙箱隔离**: 生产环境务必启用工具沙箱
- **备份策略**: 定期用 backup 命令备份配置
- **日志监控**: 配置日志级别以便排障
