# OpenClaw 故障排除指南

## 常见问题

### Gateway 无法启动

**症状**: Gateway 启动失败或立即退出

**排查步骤**:
1. 检查端口占用
   ```bash
   openclaw doctor
   ```

2. 检查配置文件
   ```bash
   openclaw config get gateway
   ```

3. 查看详细日志
   ```bash
   openclaw gateway --verbose
   ```

**解决方案**:
- 使用 `--force` 终止占用端口的进程
- 检查配置文件语法
- 确保有足够的系统资源

### 渠道收不到消息

**症状**: 消息发送后无响应

**排查步骤**:
1. 确认渠道已启用
   ```bash
   openclaw channels list
   ```

2. 检查渠道状态
   ```bash
   openclaw channels status --probe
   ```

3. 检查配对状态
   ```bash
   openclaw pairing list telegram
   ```

**解决方案**:
- 确保渠道 `enabled: true`
- WhatsApp: 重新扫描二维码
- Telegram: 验证 bot token 有效
- 确认用户在允许列表中

### 模型调用失败

**症状**: AI 无响应或报错

**排查步骤**:
1. 检查模型状态
   ```bash
   openclaw models status --probe
   ```

2. 检查认证配置
   ```bash
   openclaw models auth order get --provider anthropic
   ```

3. 测试模型连接
   ```bash
   openclaw agent --message "test" --local
   ```

**解决方案**:
- 重新认证: `openclaw models auth setup-token --provider anthropic`
- 检查 API key 是否有效
- 配置故障转移模型

### 远程连接被拒绝

**症状**: 无法连接到远程 Gateway

**排查步骤**:
1. 检查 Gateway 状态
   ```bash
   openclaw gateway status
   ```

2. 检查网络连通性
   ```bash
   ping your-server
   ```

3. 检查认证配置
   ```bash
   openclaw config get gateway.auth
   ```

**解决方案**:
- 确认 Gateway 正在运行
- 检查防火墙设置
- 验证 token/password 正确
- 使用 Tailscale 或 SSH 隧道

### WhatsApp 登出问题

**症状**: WhatsApp 频繁断开或需要重新登录

**排查步骤**:
1. 检查会话状态
   ```bash
   openclaw channels status --probe
   ```

2. 检查日志
   ```bash
   openclaw logs --follow | grep whatsapp
   ```

**解决方案**:
- 确保手机保持联网
- 避免同时在多个设备使用 WhatsApp Web
- 使用专用号码而非个人号码

### OAuth Token 过期

**症状**: "OAuth token refresh failed"

**解决方案**:
```bash
# Anthropic
claude setup-token
openclaw models auth paste-token --provider anthropic

# OpenAI Codex
openclaw models auth login --provider openai-codex
```

### 内存不足

**症状**: Gateway 崩溃或响应缓慢

**排查步骤**:
1. 检查系统资源
   ```bash
   openclaw system event --text "check resources"
   ```

2. 检查会话数量
   ```bash
   openclaw sessions --verbose
   ```

**解决方案**:
- 清理旧会话
- 增加系统内存
- 配置会话压缩

## 诊断命令

### 完整诊断

```bash
openclaw doctor --deep
```

### 安全审计

```bash
openclaw security audit --deep
```

### 健康检查

```bash
openclaw health --verbose
```

### 状态检查

```bash
openclaw status --deep --usage
```

## 日志分析

### 实时日志

```bash
openclaw logs --follow
```

### 过滤日志

```bash
openclaw logs --follow | grep -i error
```

### JSON 格式

```bash
openclaw logs --json | jq 'select(.level == "error")'
```

## 重置操作

### 重置配置

```bash
openclaw reset --scope config
```

### 重置凭证

```bash
openclaw reset --scope config+creds+sessions
```

### 完全重置

```bash
openclaw reset --scope full --yes
```

## 获取帮助

- **常见问题**: FAQ
- **故障排除**: 排障指南
- **GitHub Issues**: 提交问题
- **中文社区**: GitHub Discussions

## 预防措施

### 定期备份

```bash
openclaw backup
```

### 监控日志

配置日志级别以便排障：
```json
{
  "logging": {
    "level": "debug"
  }
}
```

### 密钥管理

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

### 沙箱隔离

生产环境启用工具沙箱：
```json
{
  "sandbox": {
    "enabled": true,
    "type": "docker"
  }
}
```
