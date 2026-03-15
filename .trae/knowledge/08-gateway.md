# OpenClaw Gateway 配置

## 基本概念

Gateway 是 OpenClaw 的中央协调器，负责：
- 消息路由
- 认证授权
- 会话管理
- 安全边界
- API 服务

## 启动 Gateway

```bash
# 基本启动
openclaw gateway

# 指定端口
openclaw gateway --port 18789

# 绑定地址
openclaw gateway --bind lan

# 开发模式
openclaw --dev gateway
```

## 配置文件

### 基本配置

```json
{
  "gateway": {
    "port": 18789,
    "bind": "loopback",
    "auth": {
      "token": "your-secure-token"
    }
  }
}
```

### 绑定选项

- `loopback`: 仅本地访问（默认）
- `lan`: 局域网访问
- `tailnet`: Tailscale 网络
- `auto`: 自动选择
- `custom`: 自定义地址

### 认证配置

```json
{
  "gateway": {
    "auth": {
      "token": "your-secure-token"
    }
  }
}
```

或使用密码：
```json
{
  "gateway": {
    "auth": {
      "password": "your-password"
    }
  }
}
```

## 服务管理

### 安装服务

```bash
# macOS (launchd)
openclaw gateway install

# Linux (systemd)
openclaw gateway install
```

### 服务操作

```bash
# 查看状态
openclaw gateway status

# 启动
openclaw gateway start

# 停止
openclaw gateway stop

# 重启
openclaw gateway restart

# 卸载
openclaw gateway uninstall
```

## 热重载

Gateway 支持配置热重载：

```json
{
  "gateway": {
    "reload": {
      "mode": "hybrid"
    }
  }
}
```

模式：
- `hybrid`: 热应用安全更改，关键更改时重启（默认）
- `off`: 禁用热重载

## 远程访问

### Tailscale（推荐）

```bash
openclaw gateway --tailscale serve
```

### SSH 隧道

```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```

### 配置远程客户端

```json
{
  "gateway": {
    "remoteUrl": "ws://your-server:18789",
    "remoteToken": "your-token"
  }
}
```

## 多 Gateway 配置

### 使用 Profile

```bash
# 主 Gateway
openclaw --profile main gateway --port 18789

# 救援 Gateway
openclaw --profile rescue gateway --port 19001
```

### Dev 模式

```bash
# 完全隔离的 dev 实例
openclaw --dev setup
openclaw --dev gateway --allow-unconfigured
```

Dev 模式默认值：
- 状态目录: `~/.openclaw-dev`
- Gateway 端口: 19001
- 浏览器端口: 19003
- Canvas 端口: 19005

## 协议

### WebSocket 连接

客户端必须发送的第一帧：
```json
{
  "type": "req",
  "id": "unique-id",
  "method": "connect",
  "params": {
    "minProtocol": 1,
    "maxProtocol": 1,
    "client": {
      "id": "client-id",
      "displayName": "My Client",
      "version": "1.0.0",
      "platform": "macos"
    },
    "auth": {
      "token": "your-token"
    }
  }
}
```

### 方法

- `health`: 完整健康快照
- `status`: 简短摘要
- `system-presence`: 当前 presence 列表
- `send`: 发送消息
- `agent`: 运行智能体轮次

### 事件

- `agent`: 智能体流式输出
- `presence`: presence 更新
- `tick`: 保活
- `shutdown`: Gateway 退出

## 日志

### 查看日志

```bash
# 实时日志
openclaw logs --follow

# 限制行数
openclaw logs --limit 200

# JSON 格式
openclaw logs --json
```

### 日志级别

```json
{
  "logging": {
    "level": "debug"
  }
}
```

级别：`debug`, `info`, `warn`, `error`

## 故障排除

### 端口被占用

```bash
openclaw gateway --force
```

### 检查健康状态

```bash
openclaw health
openclaw gateway status
```

### 深度诊断

```bash
openclaw doctor --deep
```

## 安全最佳实践

1. **使用 Token 认证**: 即使在本地也建议配置 token
2. **限制绑定地址**: 生产环境使用 `loopback` 或 VPN
3. **定期更新 Token**: 定期更换认证 token
4. **启用日志审计**: 记录所有操作
5. **使用沙箱**: 隔离工具执行环境

## systemd 配置（Linux）

```ini
[Unit]
Description=OpenClaw Gateway
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/openclaw gateway --port 18789
Restart=always
RestartSec=5
Environment=OPENCLAW_GATEWAY_TOKEN=your-token
WorkingDirectory=/home/youruser

[Install]
WantedBy=default.target
```

启用 lingering：
```bash
sudo loginctl enable-linger youruser
```
