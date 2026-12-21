---
layout: post
comments: true
title: 'Anthropic 至少明牌设限，OpenAI 是黑箱处决 + 全程隐身'
excerpt: '10 个月付费 $1,520，用 Codex 订阅官方赠送 API credits 跑开源 Promptfoo 评测，4 分钟直接 HTTP 429 access_terminated 永久封号，次日模板拒信关闭一切申诉。'
description: '10 个月付费 $1,520，用 Codex 订阅官方赠送 API credits 跑开源 Promptfoo 评测，4 分钟直接 HTTP 429 access_terminated 永久封号，次日模板拒信关闭一切申诉。'
categories: AI
date: '2026-12-21T11:30:00+08:00'
draft: false
cover:
  image: posts/at-least-anthropic-tells-you-what-it-blocks/anthropic-vs-openai-zh.png
  relative: false
  alt: 'Anthropic 12 月 18 日新规与 OpenAI 12 月 5 日黑箱封号对比图'
  caption: 'Anthropic 把红线写在明面；OpenAI 静默处决后彻底关门。'
images:
  - posts/at-least-anthropic-tells-you-what-it-blocks/anthropic-vs-openai-zh.png
---

今天 HN 热榜第一是《[再见，Anthropic](https://verne.sh/goodbye-anthropic/)》——作者累计给 Anthropic 付了 $5,945.90，因反感官方 12 月 18 日公告限制下一代 Opus 参与 LLM 预训练，直接退订删 App。评论区一片声音在说“正好转去用 OpenAI / Astra”。

先把话说死：我对 Anthropic 同样深恶痛绝，那种爹味十足、肆意替用户决定能思考什么的封闭产品，我本人绝对不会使用。写这篇绝不是替 Anthropic 洗地，而是提醒准备“逃离 A 投奔 O”的人——你只是从一个摆在明面上的坑，跳进了另一个连坑盖都不掀开的黑箱陷阱。

作为一个 10 个月给 OpenAI 交了 **$1,520**（最早 1 个月 $20 + 3 个月 $100 + 最近 6 个月 $200）的个人付费用户，准备逃离 A 投奔 O 之前，先看一眼我两周前的遭遇。

**Anthropic 至少把墙砌在明面上，让你骂完还能导出数据、体面退订；OpenAI 是先递给你一张官方赠金体验券，在你跑行业标准评测时一枪毙了账号，然后用一封机器人邮件彻底隐身。**

## 事发经过：三裁判同轮对照，仅 OpenAI 4 分钟永封

12 月 5 日，我用 Codex 订阅官方附带的促销 API credits，通过标准官方接口 `https://api.openai.com/v1/chat/completions` 调用 `gpt-6.2-astra`，给我的开源工程规范项目 [cooperative-answering](https://github.com/Kuro96/cooperative-answering) 跑 Promptfoo 双盲裁判评测（[评测仓库](https://github.com/Kuro96/cooperative-answering-benchmark)）。

请求是再常规不过的 LLM-as-a-Judge：把匿名候选输出按公开 rubric 打分返回 JSON，既不训练模型也不做蒸馏。同一轮并发 24 跑了 3 个裁判——`gpt-6.2-astra`、`deepseek-flash`、`models-gemini-4-neon`，总计 1,782 票。

DeepSeek 和 Gemini 全程正常完成。跑到第 4 分钟、推进到约 `100/1782` 票（落到 OpenAI 大约仅 33–50 次请求）时，接口既没有返回 `rate_limit_exceeded` 限流退避，也没有任何警告或降级，直接丢出永久封号错误：

```
API call error: HttpRateLimitError: Quota exceeded: HTTP 429 Too Many Requests (code: access_terminated)
```

账号瞬间停用，10 个月的订阅历史和剩余赠金额度一并归零。

> **关于仓库历史的主动说明：**评测仓库早期提交曾包含一个未启用的消费级 OAuth 适配器（`codex-sub`），已在申诉前为遵守条款通过提交 `b60c8b6` 移除。12 月 5 日事发当次评测 100% 走标准官方 API Key 与 `/v1/chat/completions` 端点。

## 次日模板拒信：关闭一切申诉，然后请找帮助中心

12 月 7 日，我整理了完整时间线、报错单号和两个公开 GitHub 仓库链接提交申诉。次日（12 月 8 日 14:34），`trustandsafety@tm.openai.com` 发来一封毫无解释的模板回复：

> 感谢你就停用账户访问权限的决定提出申诉。在仔细审核你的账户后，我们维持停用你访问权限的决定。我们将不再考虑此案件的其他申诉请求。

落款下面还紧跟着一句标准页脚：“如有任何疑问，请通过帮助中心与我们联系。”违反了哪一条款？不告知。人工复核了哪一行日志？不存在。

![OpenAI Trust & Safety 12 月 8 日模板拒信截图](appeal-rejection-redacted.png)

*2026 年 12 月 8 日 14:34 收到来自 trustandsafety@tm.openai.com 的模板拒信（单号已打码），零条款说明。*

## 明暗对比与“Codex 赠金”的事实陷阱

![Anthropic 12 月 18 日新规与 OpenAI 12 月 5 日黑箱封号对比图](anthropic-vs-openai-zh.png)

*Anthropic 把红线写在明面；OpenAI 静默处决后彻底关门。*

无论 OpenAI 主观意图如何，**「Codex 订阅送 API credits」+「把常规评测误杀为反蒸馏的零容忍风控」+「模板邮件永闭申诉通道」**，在客观效果上就是事实上的钓鱼陷阱：用免费额度把重度开发者引上官方 API，4 分钟内连老账号带剩余赠金一并清零，连解释都不给。

## 给开发者的两条保命建议

事发后，我不得不在开源评测仓库的 `src/config/settings.js` 里硬编码 `assertAllowedJudge` 校验，启动时直接拒绝任何 GPT / OpenAI 模型进入裁判列表，并在 README 顶部挂了红色高危警告，防止其他复现者跟着炸号。

![12 月 5 日报错终端日志与 settings.js 硬编码拦截 OpenAI 裁判代码](evidence-log-and-guard.png)

*上：12 月 5 日三裁判并发实测报错日志；下：为防他人踩坑，在开源仓库硬编码拦截 GPT/OpenAI 作为裁判。*

结论很简单：不要把关键工作流托付给任何一家封闭守门人。优先使用开放权重模型和多供应商方案，把密钥、数据和退出通道握在自己手里。

---

开源仓库：[cooperative-answering](https://github.com/Kuro96/cooperative-answering) · [benchmark](https://github.com/Kuro96/cooperative-answering-benchmark)

2026-12-21
