# Awesome AI 编程与 LLM API 导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理 AI 编程工具、大模型 API 聚合与 MCP 生态的中文导航。持续更新，欢迎 Star 和 PR。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型，按量计费。
> 支持模型厂商：OpenAI、Anthropic Claude、DeepSeek、Moonshot Kimi、Z.AI GLM、xAI Grok、MiniMax、StepFun、Xiaomi MiMo 等。
> 人民币按量计费透明（¥1 = 500,000 quota），**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929

## 一、大模型 API 中转与聚合

一个 Key 调用多家模型，通常同时兼容 OpenAI 与 Anthropic 协议，适合国内开发者和 AI 工具用户。

| 名称 | 说明 | 链接 |
| --- | --- | --- |
| **Tuomi Token** | 35 个模型聚合，OpenAI 兼容 + Anthropic `/v1/messages`，按量计费，新用户送 ¥0.5 | [tuomi.club](https://tuomi.club) |
| OpenRouter | 海外多模型聚合网关 | [openrouter.ai](https://openrouter.ai) |
| LiteLLM | 开源自部署 LLM 网关 | [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) |
| New API | 开源大模型网关与分发系统 | [github.com/QuantumNous/new-api](https://github.com/QuantumNous/new-api) |
| One API | 开源 LLM 接口管理与分发 | [github.com/songquanpeng/one-api](https://github.com/songquanpeng/one-api) |

> 选 API 中转时重点看：协议兼容（OpenAI / Anthropic）、计价是否透明、有没有配置教程和售后渠道、能不能先体验再充值。

## 二、AI 编程 CLI

| 工具 | 简介 | 链接 |
| --- | --- | --- |
| Claude Code | Anthropic 官方命令行 AI 编程助手 | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| Codex CLI | OpenAI 命令行编程助手 | [github.com/openai/codex](https://github.com/openai/codex) |
| Gemini CLI | Google 开源命令行 AI 助手 | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| Aider | 终端里的结对编程工具 | [github.com/Aider-AI/aider](https://github.com/Aider-AI/aider) |
| OpenCode | 开源终端 AI 编程代理 | [github.com/sst/opencode](https://github.com/sst/opencode) |

## 三、IDE 插件与编辑器

| 工具 | 简介 | 链接 |
| --- | --- | --- |
| Cline | VS Code 开源 AI 编程助手 | [github.com/cline/cline](https://github.com/cline/cline) |
| Roo Code | Cline 社区分支，多模式代理 | [github.com/RooCodeInc/Roo-Code](https://github.com/RooCodeInc/Roo-Code) |
| Continue | 开源 VS Code / JetBrains 助手 | [github.com/continuedev/continue](https://github.com/continuedev/continue) |
| Cursor | AI 优先的代码编辑器 | [cursor.com](https://cursor.com) |
| Zed | 高性能协作编辑器，内置 AI | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |

## 四、MCP 与 Agent 生态

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| MCP 官方 Servers | Model Context Protocol 官方服务器集合 | [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) |
| Awesome MCP Servers | 社区维护的 MCP 服务器大全 | [github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) |
| MCP 规范 | 协议规范文档 | [modelcontextprotocol.io](https://modelcontextprotocol.io) |

## 五、接入 Tuomi Token（示例）

```bash
# OpenAI 兼容
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"

# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

详细配置见官方教程：<https://tuomi.club/docs>

## 贡献

欢迎提 PR 补充工具或修正失效链接；请保持链接有效、描述一句话说清。

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

## 国内热门关键词

`AI 编程` `API 中转` `大模型 API` `国产大模型` `DeepSeek` `通义千问` `Kimi` `Claude Code` `OpenAI 兼容` `新用户免费额度`

