# OpenClaw 项目概述

## 什么是 OpenClaw

OpenClaw 是一个开源的个人 AI 助手，本地运行，支持 macOS / Windows / Linux。它通过多渠道消息入口（WhatsApp、Telegram、Discord 等）接收指令，使用 Browser / Exec / Web 等工具执行真实任务，并通过 Gateway 提供安全边界。

## 核心特性

- **渠道入口**: WhatsApp、Telegram、Discord、飞书、Slack 等主流平台
- **工具执行**: 浏览器控制、文件操作、系统命令、自动化能力
- **安全边界**: Gateway 提供清晰的权限与认证收敛
- **多模型支持**: Claude、GPT、国产大模型和本地模型（Ollama/vLLM）

## 安装要求

需要 Node.js（建议：Node ≥ 22）

安装命令：
```bash
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash
```

## 快速开始路径

1. 安装体验 → 快速开始发送第一条消息
2. Wizard 向导了解基本命令 → 命令行入门
3. 接入常用渠道 → 渠道配置
4. 配置模型和故障转移 → Provider 指南
5. 让 AI 能执行任务 → 工具系统

## 适用场景

### 个人效率
- 消息聚合：把 WhatsApp、Telegram、企业微信的消息统一到一个 AI 助手
- 智能提醒：结合 Gmail 和日历，自动生成每日任务清单
- 知识检索：通过 Web 工具搜索资料，自动整理摘要

### 团队协作
- 客服机器人：接入企业渠道，自动回复常见问题
- 内容审核：监听群消息，自动标记重要信息
- 定期报告：Cron 定时抓取数据，生成周报发送到群

### 开发者工具
- 代码审查：接收 GitHub Webhook，AI 分析代码变更
- CI/CD 通知：构建失败时自动通知，附带错误分析
- API 测试：通过聊天触发 Web 工具，测试接口状态
