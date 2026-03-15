# OpenClaw 工具系统

## 工具配置

### 全局允许/拒绝

```json
{
  "tools": {
    "allow": ["group:fs", "browser"],
    "deny": ["exec"]
  }
}
```

### 工具配置文件

```json
{
  "tools": {
    "profile": "coding"
  }
}
```

可用配置文件：
- `minimal`: 仅 session_status
- `coding`: group:fs, group:runtime, group:sessions, group:memory, image
- `messaging`: group:messaging, sessions_list, sessions_history, sessions_send, session_status
- `full`: 无限制

### 工具组

| 组 | 包含的工具 |
|----|-----------|
| `group:runtime` | exec, bash, process |
| `group:fs` | read, write, edit, apply_patch |
| `group:sessions` | sessions_list, sessions_history, sessions_send, sessions_spawn, session_status |
| `group:memory` | memory_search, memory_get |
| `group:web` | web_search, web_fetch |
| `group:ui` | browser, canvas |
| `group:automation` | cron, gateway |
| `group:messaging` | message |
| `group:nodes` | nodes |
| `group:openclaw` | 所有内置 OpenClaw 工具 |

## 核心工具

### exec - 执行命令

在工作区中运行 shell 命令：

```json
{
  "action": "exec",
  "command": "ls -la",
  "timeout": 1800,
  "background": false
}
```

参数：
- `command`（必需）: 要执行的命令
- `timeout`: 超时秒数（默认 1800）
- `background`: 立即后台运行
- `yieldMs`: 超时后自动后台运行（默认 10000）
- `host`: sandbox | gateway | node
- `security`: deny | allowlist | full

### process - 管理后台进程

```json
{ "action": "list" }
{ "action": "poll", "sessionId": "..." }
{ "action": "log", "sessionId": "...", "offset": 0, "limit": 100 }
{ "action": "kill", "sessionId": "..." }
```

### browser - 浏览器控制

```json
{
  "action": "status"
}
{
  "action": "start",
  "profile": "chrome"
}
{
  "action": "snapshot",
  "type": "ai"
}
{
  "action": "act",
  "ref": "e12",
  "operation": "click"
}
{
  "action": "navigate",
  "url": "https://example.com"
}
{
  "action": "screenshot"
}
```

操作：
- `status`, `start`, `stop`
- `tabs`, `open`, `focus`, `close`
- `snapshot` (aria/ai)
- `screenshot`
- `act` (click/type/press/hover/drag/select/fill/resize/wait/evaluate)
- `navigate`, `console`, `pdf`, `upload`, `dialog`

### web_search - 网络搜索

```json
{
  "action": "web_search",
  "query": "OpenClaw documentation",
  "count": 5
}
```

需要 Brave API 密钥：
```bash
openclaw configure --section web
```

### web_fetch - 获取网页内容

```json
{
  "action": "web_fetch",
  "url": "https://example.com",
  "extractMode": "markdown",
  "maxChars": 10000
}
```

### message - 消息发送

```json
{
  "action": "send",
  "channel": "telegram",
  "to": "123456789",
  "message": "Hello!"
}
```

操作：
- `send`, `poll`, `react`, `reactions`, `read`, `edit`, `delete`
- `pin`, `unpin`, `list-pins`
- `thread-create`, `thread-list`, `thread-reply`
- `search`, `sticker`

### cron - 定时任务

```json
{
  "action": "status"
}
{
  "action": "list"
}
{
  "action": "add",
  "name": "daily-report",
  "cron": "0 9 * * *",
  "message": "Generate daily report"
}
{
  "action": "run",
  "id": "cron-id"
}
```

### nodes - 节点管理

```json
{
  "action": "status"
}
{
  "action": "describe",
  "node": "office-mac"
}
{
  "action": "notify",
  "node": "office-mac",
  "title": "Alert",
  "body": "Something happened"
}
{
  "action": "run",
  "node": "office-mac",
  "command": ["echo", "Hello"]
}
```

### memory_search - 记忆搜索

```json
{
  "action": "memory_search",
  "query": "Python 最佳实践"
}
```

### sessions_* - 会话管理

```json
{
  "action": "sessions_list",
  "limit": 10
}
{
  "action": "sessions_history",
  "sessionKey": "main",
  "limit": 50
}
{
  "action": "sessions_send",
  "sessionKey": "main",
  "message": "Hello"
}
{
  "action": "sessions_spawn",
  "task": "Research topic",
  "agentId": "researcher"
}
```

### image - 图像分析

```json
{
  "action": "image",
  "image": "/path/to/image.png",
  "prompt": "Describe this image"
}
```

## 按提供商限制工具

```json
{
  "tools": {
    "profile": "coding",
    "byProvider": {
      "google-antigravity": { "profile": "minimal" },
      "openai/gpt-5.2": { "allow": ["group:fs", "sessions_list"] }
    }
  }
}
```

## 按智能体限制工具

```json
{
  "agents": {
    "list": [
      {
        "id": "support",
        "tools": {
          "profile": "messaging",
          "allow": ["slack"]
        }
      }
    ]
  }
}
```

## 沙箱配置

```json
{
  "sandbox": {
    "enabled": true,
    "type": "docker",
    "allowNetwork": true,
    "filesystem": {
      "readonly": ["/etc", "/usr"],
      "writeable": ["~/workspace"]
    }
  }
}
```

## 审批流程

危险操作可以配置审批流程：

```json
{
  "approvals": {
    "exec": {
      "mode": "on-miss",
      "allowlist": ["ls", "cat", "echo"]
    }
  }
}
```
