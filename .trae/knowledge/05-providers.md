# OpenClaw 模型提供商配置

## 支持的提供商

| 提供商 | 认证方式 | 说明 |
|--------|----------|------|
| Anthropic | API Key / setup-token | Claude 模型系列 |
| OpenAI | API Key / OAuth | GPT 模型系列 |
| OpenRouter | API Key | 统一网关 |
| Ollama | 本地 | 本地模型 |
| Qwen | OAuth | 通义千问 |
| Moonshot | API Key | Kimi + Kimi Coding |
| MiniMax | API Key | MiniMax 模型 |
| GLM | API Key | 智谱模型 |
| Venice | API Key | 注重隐私 |

## Anthropic (Claude)

### 方式 A：API Key

```bash
# 交互式设置
openclaw onboard --auth-choice openai-api-key

# 非交互式
openclaw onboard --anthropic-api-key "$ANTHROPIC_API_KEY"
```

配置：
```json
{
  "env": { "ANTHROPIC_API_KEY": "sk-ant-..." },
  "agents": { "defaults": { "model": { "primary": "anthropic/claude-opus-4-5" } } }
}
```

### 方式 B：setup-token

```bash
# 在 Gateway 主机上运行
claude setup-token

# 或使用 OpenClaw CLI
openclaw models auth setup-token --provider anthropic
```

配置：
```json
{
  "agents": { "defaults": { "model": { "primary": "anthropic/claude-opus-4-5" } } }
}
```

### 提示缓存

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

缓存选项：
- `none`: 无缓存
- `short`: 5 分钟（API Key 默认）
- `long`: 1 小时

## OpenAI

### 方式 A：API Key

```bash
openclaw onboard --auth-choice openai-api-key
# 或
openclaw onboard --openai-api-key "$OPENAI_API_KEY"
```

配置：
```json
{
  "env": { "OPENAI_API_KEY": "sk-..." },
  "agents": { "defaults": { "model": { "primary": "openai/gpt-5.1-codex" } } }
}
```

### 方式 B：Codex 订阅

```bash
openclaw onboard --auth-choice openai-codex
# 或
openclaw models auth login --provider openai-codex
```

配置：
```json
{
  "agents": { "defaults": { "model": { "primary": "openai-codex/gpt-5.3-codex" } } }
}
```

## Ollama（本地模型）

### 安装 Ollama

```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# 拉取模型
ollama pull llama3
```

### 配置

```json
{
  "agents": { "defaults": { "model": { "primary": "ollama/llama3" } } }
}
```

## 国产模型

### 通义千问 (Qwen)

```bash
openclaw models auth login --provider qwen
```

配置：
```json
{
  "agents": { "defaults": { "model": { "primary": "qwen/qwen-max" } } }
}
```

### 智谱 GLM

```bash
openclaw onboard --auth-choice apiKey --provider glm
```

配置：
```json
{
  "env": { "GLM_API_KEY": "..." },
  "agents": { "defaults": { "model": { "primary": "glm/glm-4" } } }
}
```

### Kimi (Moonshot)

```bash
openclaw onboard --moonshot-api-key "$MOONSHOT_API_KEY"
```

配置：
```json
{
  "env": { "MOONSHOT_API_KEY": "..." },
  "agents": { "defaults": { "model": { "primary": "moonshot/moonshot-v1-8k" } } }
}
```

### MiniMax

```bash
openclaw onboard --minimax-api-key "$MINIMAX_API_KEY"
```

配置：
```json
{
  "env": { "MINIMAX_API_KEY": "..." },
  "agents": { "defaults": { "model": { "primary": "minimax/abab6.5-chat" } } }
}
```

## 故障转移配置

### 添加故障转移模型

```bash
openclaw models fallbacks add openai/gpt-4
openclaw models fallbacks add anthropic/claude-3-opus
```

### 配置文件

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-5",
        "fallbacks": [
          "openai/gpt-4",
          "anthropic/claude-3-opus"
        ]
      }
    }
  }
}
```

## 模型别名

```bash
# 添加别名
openclaw models aliases add smart anthropic/claude-opus-4-5

# 使用别名
openclaw models set smart
```

配置：
```json
{
  "models": {
    "aliases": {
      "smart": "anthropic/claude-opus-4-5",
      "fast": "openai/gpt-3.5-turbo"
    }
  }
}
```

## 常见问题

### 401 错误/令牌失效

重新认证：
```bash
openclaw models auth setup-token --provider anthropic
```

### No API key found for provider

认证是按智能体的，需要为新智能体重新配置：
```bash
openclaw models status
```

### No available auth profile

检查不可用的配置：
```bash
openclaw models status --json
```
