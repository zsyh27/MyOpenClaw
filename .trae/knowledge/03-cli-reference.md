# OpenClaw CLI 命令参考

## 全局标志

- `--dev`: 将状态隔离到 ~/.openclaw-dev 下并调整默认端口
- `--profile <name>`: 将状态隔离到 ~/.openclaw-<name> 下
- `--no-color`: 禁用 ANSI 颜色
- `--update`: openclaw update 的简写（仅限源码安装）
- `-V, --version, -v`: 打印版本并退出

## 核心命令

### 设置与新手引导

```bash
# 初始化配置 + 工作区
openclaw setup [--workspace <dir>] [--wizard] [--mode <local|remote>]

# 交互式向导，设置 Gateway、工作区和 Skills
openclaw onboard [--reset] [--mode <local|remote>]

# 交互式配置向导
openclaw configure

# 非交互式配置辅助
openclaw config get <path>
openclaw config set <path> <value>
openclaw config unset <path>
```

### 健康检查

```bash
# 健康检查 + 快速修复
openclaw doctor [--deep] [--yes]

# 显示状态
openclaw status [--deep] [--usage]

# 从运行中的 Gateway 获取健康状态
openclaw health
```

### Gateway 管理

```bash
# 运行 Gateway
openclaw gateway [--port <port>] [--bind <loopback|lan|tailnet|auto>]

# 服务管理
openclaw gateway install
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway status
openclaw gateway uninstall

# 查看日志
openclaw logs [--follow] [--limit 200]
```

### 渠道管理

```bash
# 列出渠道
openclaw channels list

# 检查渠道状态
openclaw channels status [--probe]

# 添加渠道
openclaw channels add --channel <whatsapp|telegram|discord|...> --account <id>

# 移除渠道
openclaw channels remove --channel <name> --account <id>

# 登录（WhatsApp）
openclaw channels login --channel whatsapp

# 登出
openclaw channels logout --channel <name>
```

### 模型管理

```bash
# 查看模型状态
openclaw models status [--probe]

# 列出可用模型
openclaw models list [--all]

# 设置默认模型
openclaw models set <model>

# 设置图像模型
openclaw models set-image <model>

# 认证设置
openclaw models auth setup-token --provider anthropic
openclaw models auth paste-token --provider <name>

# 故障转移配置
openclaw models fallbacks list
openclaw models fallbacks add <model>
openclaw models fallbacks remove <model>
```

### 智能体管理

```bash
# 运行智能体回合
openclaw agent --message <text> [--to <dest>] [--channel <name>]

# 列出智能体
openclaw agents list

# 添加智能体
openclaw agents add [name] --workspace <dir> --model <id>

# 删除智能体
openclaw agents delete <id>
```

### 消息发送

```bash
# 发送消息
openclaw message send --target <num> --message "hi" [--media <path>]

# 其他消息操作
openclaw message poll --channel discord --target channel:123 --poll-question "Question?"
openclaw message react --channel <name> --emoji "👍"
```

### 定时任务

```bash
# 查看定时任务状态
openclaw cron status

# 列出定时任务
openclaw cron list

# 添加定时任务
openclaw cron add --name <name> --at <time> --message <text>

# 编辑/删除
openclaw cron edit <id>
openclaw cron rm <id>

# 启用/禁用
openclaw cron enable <id>
openclaw cron disable <id>
```

### 配对管理

```bash
# 列出待处理配对请求
openclaw pairing list <channel>

# 批准配对
openclaw pairing approve <channel> <code>
```

### 记忆管理

```bash
# 查看记忆状态
openclaw memory status

# 重新索引记忆
openclaw memory index

# 搜索记忆
openclaw memory search "<query>"
```

### 安全审计

```bash
# 安全审计
openclaw security audit [--deep] [--fix]
```

### 插件管理

```bash
# 列出插件
openclaw plugins list

# 安装插件
openclaw plugins install <path|.tgz|npm-spec>

# 启用/禁用插件
openclaw plugins enable <id>
openclaw plugins disable <id>
```

## 常用场景命令

### 快速启动

```bash
# 首次设置
openclaw setup --wizard

# 启动 Gateway
openclaw gateway

# 检查状态
openclaw status
```

### Telegram 设置

```bash
# 添加 Telegram 渠道
openclaw channels add --channel telegram --token "YOUR_BOT_TOKEN"

# 检查状态
openclaw channels status --probe
```

### WhatsApp 设置

```bash
# 登录 WhatsApp
openclaw channels login --channel whatsapp

# 扫描二维码后启动 Gateway
openclaw gateway
```

### 模型配置

```bash
# 设置 Claude
openclaw models auth setup-token --provider anthropic

# 设置默认模型
openclaw models set anthropic/claude-opus-4-5

# 检查模型状态
openclaw models status --probe
```
