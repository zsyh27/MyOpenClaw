# OpenClaw 渠道配置

## 支持的渠道

| 渠道 | 状态 | 说明 |
|------|------|------|
| WhatsApp | 生产可用 | 通过 Baileys，需要二维码配对 |
| Telegram | 生产可用 | 通过 grammY Bot API，支持群组 |
| Discord | 生产可用 | Discord Bot API + Gateway |
| Slack | 生产可用 | Bolt SDK |
| 飞书 | 插件 | 飞书（Lark）机器人 |
| Signal | 生产可用 | signal-cli，注重隐私 |
| iMessage | 生产可用 | 推荐 BlueBubbles |
| Microsoft Teams | 插件 | Bot Framework |
| IRC | 生产可用 | 传统 IRC 服务器 |
| Matrix | 插件 | Matrix 协议 |
| WebChat | 生产可用 | 基于 WebSocket 的 Web 界面 |

## Telegram 配置

### 快速设置

1. 通过 @BotFather 创建机器人
2. 确认用户名确实是 @BotFather
3. 复制 token
4. 配置 token

### 最小配置

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "123:abc",
      "dmPolicy": "pairing"
    }
  }
}
```

### 群组配置

```json
{
  "channels": {
    "telegram": {
      "groups": {
        "-1001234567890": { "requireMention": false },
        "*": { "requireMention": true }
      }
    }
  }
}
```

### 访问控制

- **dmPolicy**: 私信策略
  - `pairing`: 未知发送者收到配对码（默认）
  - `allowlist`: 只允许 allowFrom 中的用户
  - `open`: 允许所有私信
  - `disabled`: 禁用私信

- **groupPolicy**: 群组策略
  - `allowlist`: 只允许 groupAllowFrom 中的发送者（默认）
  - `open`: 允许群组中所有发送者
  - `disabled`: 不接受群组消息

### 流式传输

Telegram 支持草稿流式传输：

```json
{
  "channels": {
    "telegram": {
      "streamMode": "partial"
    }
  }
}
```

## WhatsApp 配置

### 快速设置

1. 使用单独的手机号码（推荐）
2. 配置 WhatsApp
3. 运行 `openclaw channels login` 扫描二维码
4. 启动 Gateway

### 最小配置

```json
{
  "channels": {
    "whatsapp": {
      "dmPolicy": "allowlist",
      "allowFrom": ["+15551234567"]
    }
  }
}
```

### 个人号码模式

如果使用个人 WhatsApp 号码：

```json
{
  "channels": {
    "whatsapp": {
      "selfChatMode": true,
      "dmPolicy": "allowlist",
      "allowFrom": ["+15551234567"]
    }
  }
}
```

### 已读回执

```json
{
  "channels": {
    "whatsapp": {
      "sendReadReceipts": false
    }
  }
}
```

### 确认表情

```json
{
  "channels": {
    "whatsapp": {
      "ackReaction": {
        "emoji": "👀",
        "direct": true,
        "group": "mentions"
      }
    }
  }
}
```

## Discord 配置

### 快速设置

1. 在 Discord Developer Portal 创建应用
2. 创建 Bot 用户并获取 token
3. 邀请 Bot 到服务器
4. 配置 token

### 最小配置

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "botToken": "YOUR_BOT_TOKEN",
      "dmPolicy": "pairing"
    }
  }
}
```

## 飞书配置

飞书需要单独安装插件：

```bash
openclaw plugins install @openclaw/plugin-feishu
```

### 配置

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "appSecret": "YOUR_APP_SECRET"
    }
  }
}
```

## 多账户支持

大多数渠道支持多账户配置：

```json
{
  "channels": {
    "telegram": {
      "accounts": {
        "main": {
          "botToken": "TOKEN_1",
          "name": "Main Bot"
        },
        "alerts": {
          "botToken": "TOKEN_2",
          "name": "Alerts Bot"
        }
      }
    }
  }
}
```

## 常见问题

### Gateway 无法启动

检查端口占用：
```bash
openclaw doctor
```

### 渠道收不到消息

1. 确认渠道已启用
2. 确认账号已配对
3. 检查 Gateway 日志：
```bash
openclaw logs --follow
```

### 模型调用失败

排查模型状态：
```bash
openclaw models status --probe
```

### 远程连接被拒绝

检查 Gateway 认证配置：
```bash
openclaw gateway status
```
