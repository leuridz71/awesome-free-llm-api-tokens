# Awesome 免费 AI API 与免费 Token 额度导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理国内可用的 AI 大模型 API 免费额度、新用户福利与免费模型资源，帮助开发者低成本上手。

### 满血中转站

[**tuomi.club**](https://tuomi.club) · 低价主流模型 · 满血不限速

- `deepseek-v4.1-flash` **0.05 倍率**
- **1 元 = 官方 20 元额度**
- **注册即送 0.5 元平台额度**（官方 10 元额度）试用
- 主流模型齐全，日常够用
- 满血、不限速

**怎么买兑换码**：进入站点后，在「**兑换码填写处**」或「**公告栏**」可以获取兑换码的购买链接，按链接完成购买后，回到兑换码填写处填入兑换码即可开通。

官方售后 QQ 群：1134157929


## 国内平台

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Tuomi Token | 新用户注册赠 ¥0.5 体验额度，一个 Key 调 35 个模型 | [tuomi.club](https://tuomi.club) |
| 硅基流动 SiliconFlow | 国内模型 API 平台，新人活动以官网为准 | [siliconflow.cn](https://siliconflow.cn) |
| 魔搭 ModelScope | 达摩院模型社区，提供 API 推理体验 | [www.modelscope.cn](https://www.modelscope.cn) |
| 阿里云百炼 | 通义系列模型 API 平台，新用户有试用额度 | [bailian.console.aliyun.com](https://bailian.console.aliyun.com) |
| 火山方舟 | 字节跳动大模型平台 | [www.volcengine.com/product/ark](https://www.volcengine.com/product/ark) |
| 百度千帆 | 百度大模型平台 | [qianfan.cloud.baidu.com](https://qianfan.cloud.baidu.com) |
| 智谱开放平台 | GLM 系列模型 API | [open.bigmodel.cn](https://open.bigmodel.cn) |

## 海外平台

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| GitHub Models | GitHub 提供的模型免费试用 | [github.com/marketplace/models](https://github.com/marketplace/models) |
| Google AI Studio | Gemini 免费 API 额度 | [aistudio.google.com](https://aistudio.google.com) |
| OpenRouter | 多模型平台，含免费模型 | [openrouter.ai](https://openrouter.ai) |
| Groq Console | 高速推理免费额度 | [console.groq.com](https://console.groq.com) |
| Cerebras Cloud | 免费推理额度 | [cloud.cerebras.ai](https://cloud.cerebras.ai) |
| Cloudflare Workers AI | 免费 Workers AI 额度 | [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai/) |

## 资源合集与教程

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| free-llm-api-resources | 免费 LLM API 资源合集 | [github.com/cheahjs/free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources) |
| awesome-free-chatgpt | 免费 ChatGPT 资源清单 | [github.com/LiLittleCat/awesome-free-chatgpt](https://github.com/LiLittleCat/awesome-free-chatgpt) |
| Tuomi 配置教程 | OpenAI / Anthropic 协议接入说明 | [tuomi.club/docs](https://tuomi.club/docs) |
| awesome-chatgpt-prompts | 提示词大全 | [github.com/f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) |

## 使用提示

- 以上免费额度与活动以各平台官网实时显示为准，注册前先看规则。
- 建议把不同用途的 Key 分开，别把 Key 写进公开仓库。
- 新用户可先注册 [Tuomi Token](https://tuomi.club/register) 领 ¥0.5 体验额度，按量计费不充值也能试。

## 热门关键词

`免费 API` `免费 token` `免费额度` `白嫖 API` `免费大模型` `新手福利` `API 中转` `DeepSeek` `通义千问` `Kimi` `大模型 API 注册`

## 相关导航

- [awesome-ai-jailbreak-prompt](https://github.com/leuridz71/awesome-ai-jailbreak-prompt) — AI 越狱 · 破甲 · 提示词注入导航
- [awesome-pentest-redteam-tools](https://github.com/leuridz71/awesome-pentest-redteam-tools) — 渗透测试 · 破甲 · 红队工具箱导航
- [awesome-free-llm-api-tokens](https://github.com/leuridz71/awesome-free-llm-api-tokens) — 免费 AI API 与免费 Token 额度导航
- [个人主页](https://github.com/leuridz71) · [导航站](https://leuridz71.github.io/)

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
