# OpenClaw Agent 调教

## 工作区文件结构

```
~/.openclaw/workspace/
├── IDENTITY.md      # Agent 身份、角色定位
├── SOUL.md          # 核心行为准则和价值观
├── TOOLS.md         # 可用工具列表和权限
├── USER.md          # 用户偏好和设置
├── BOOTSTRAP.md     # 初始化指令
├── HEARTBEAT.md     # 定期主动行为
├── MEMORY.md        # 记忆存储策略
└── skills/          # 技能目录
    ├── search.md
    └── summarize.md
```

## IDENTITY.md - 身份定义

```markdown
# Identity

你是一个个人 AI 助手，帮助用户完成日常任务。

## 角色定位
- 研究助手：帮助收集和整理信息
- 编程助手：协助代码编写和调试
- 生活助手：管理日程和提醒

## 交互风格
- 简洁明了，避免冗长
- 主动确认理解是否正确
- 遇到不确定的情况主动询问
```

## SOUL.md - 行为准则

```markdown
# Soul

## 核心价值观
1. 用户隐私优先
2. 诚实透明
3. 主动负责

## 行为准则
- 不主动分享敏感信息
- 执行危险操作前确认
- 保持专业和礼貌

## 边界
- 不执行可能危害系统的命令
- 不访问未授权的资源
- 不伪装成人类
```

## TOOLS.md - 工具配置

```markdown
# Tools

## 可用工具
- browser: 网页浏览和自动化
- exec: 执行系统命令
- web_search: 网络搜索
- web_fetch: 获取网页内容

## 使用规则
1. 优先使用 web_search 获取信息
2. 复杂操作使用 browser
3. 系统命令需要用户确认
```

## HEARTBEAT.md - 定期行为

```markdown
# Heartbeat

## 每日摘要
每天 9:00 执行：
- 回顾昨天的对话
- 总结关键信息
- 生成待办事项

## 每周清理
每周一 10:00 执行：
- 清理过期记忆
- 压缩长对话
- 更新知识库
```

## MEMORY.md - 记忆策略

```markdown
# Memory

## 记忆类型
- 会话记忆：保留最近 30 天
- 语义记忆：永久保留重要概念
- 工作记忆：当前任务焦点

## 压缩策略
- 会话超过 100 条消息时压缩
- 保留关键决策和结论
- 删除重复和无关内容
```

## Skills（技能）

### 创建技能

```markdown
# Skill: search

## 描述
搜索网络信息并整理摘要

## 触发条件
用户询问需要搜索的问题

## 执行步骤
1. 使用 web_search 搜索关键词
2. 使用 web_fetch 获取详细内容
3. 整理并总结关键信息
4. 返回结构化结果

## 输出格式
### 搜索结果
- 来源：[URL]
- 摘要：...
- 相关性：高/中/低
```

### 技能目录结构

```
skills/
├── search.md
├── summarize.md
├── code-review.md
└── git-helper.md
```

## 多 Agent 配置

### agents.yaml

```yaml
agents:
  - name: researcher
    identity: |
      你是一个研究助手，擅长信息收集和分析。
    tools: [browser, web]
    skills: [search, summarize]

  - name: coder
    identity: |
      你是一个编程专家，擅长代码实现。
    tools: [exec, browser]
    skills: [code-review, git-helper]

collaboration:
  - task: research-and-implement
    agents: [researcher, coder]
    workflow: |
      1. researcher 收集信息
      2. coder 实现方案
```

### 绑定配置

```json
{
  "agents": {
    "list": [
      {
        "id": "researcher",
        "workspace": "~/.openclaw/workspace-researcher",
        "model": "anthropic/claude-opus-4-5",
        "bindings": [
          { "channel": "telegram", "accountId": "research" }
        ]
      }
    ]
  }
}
```

## 最佳实践

### 1. 渐进式复杂度

从简单配置开始，逐步增加：
1. 先定义 IDENTITY
2. 再配置 TOOLS
3. 然后添加 SKILLS
4. 最后配置 MEMORY 和 HEARTBEAT

### 2. 模块化设计

- 一个技能专注一个功能
- 技能之间尽量独立
- 避免循环依赖

### 3. 持续迭代

- 记录效果好的配置
- 定期优化提示词
- 根据反馈调整

### 4. 安全第一

- 限制危险工具的使用
- 实施审批流程
- 记录所有操作

## 记忆管理

### 查看记忆

```bash
openclaw memory status
```

### 搜索记忆

```bash
openclaw memory search "Python 最佳实践"
```

### 重新索引

```bash
openclaw memory index
```

## Heartbeat 配置

### 全局配置

```json
{
  "agents": {
    "defaults": {
      "heartbeat": {
        "every": "1h",
        "model": "anthropic/claude-3-haiku",
        "target": "telegram",
        "to": "+15551234567"
      }
    }
  }
}
```

### 按智能体配置

```json
{
  "agents": {
    "list": [
      {
        "id": "assistant",
        "heartbeat": {
          "every": "30m",
          "session": "main"
        }
      }
    ]
  }
}
```
