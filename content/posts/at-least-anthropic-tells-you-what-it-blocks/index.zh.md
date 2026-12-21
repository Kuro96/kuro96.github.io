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

刚刷到今天 HN 榜一那篇[Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/)，下面一堆人在说干脆转 OpenAI / Astra。先叠个甲，Anthropic 我自己也极其讨厌，那套动不动教用户能聊什么不能聊什么的做派我根本不会碰。发这个也不是替谁说话，就是提醒一下最近在用 OpenAI 或者准备切过去的朋友，别踩我两周前刚踩过的坑。

我这个 OpenAI 账号用了十个月，前后订阅花了 $1,520（最早一个月 $20，后来三个月 $100，最近半年都是 $200）。12 月 5 号那天，我拿 Codex 订阅送的官方 API credits，走标准 `https://api.openai.com/v1/chat/completions` 调 `gpt-6.2-astra`，给自己的一个开源小项目（[cooperative-answering](https://github.com/Kuro96/cooperative-answering)，评测脚本在[这里](https://github.com/Kuro96/cooperative-answering-benchmark)）跑 Promptfoo 双盲打分。

就是很普通的 LLM-as-a-Judge，拿几个模型的回答让裁判按规则打分出个 JSON，不训练也不蒸馏。那一轮同时挂了三个裁判：`gpt-6.2-astra`、`deepseek-flash` 和 `models-gemini-4-neon`，一共 1,782 票，共享并发 24。结果 DeepSeek 和 Gemini 都好好的，跑了也就四分钟、进度刚到 `100/1782`（算下来打到 OpenAI 也就三五十次请求），终端突然全红了：

```text
API call error: HttpRateLimitError: Quota exceeded: HTTP 429 Too Many Requests (code: access_terminated)
```

连个限流 `rate_limit_exceeded` 都不给，没警告也没降级，直接把号封死了，十个月的订阅记录和剩下的 credits 一起清零。（顺便提一句省得被翻记录误会：评测仓库最早提交过一个没用上的 `codex-sub` 适配代码，申诉前已经为了合规删掉了，commit `b60c8b6` 能看到；12 月 5 号出事那次全程就是标准 API key 调官方接口。）

12 月 7 号我老老实实写了申诉，时间线、报错、两个公开仓库链接全附上了。第二天下午两点半收到 `trustandsafety@tm.openai.com` 回信，就一句话：仔细审核后维持停用，不再考虑此案件的其他申诉。落款下面还贴心地带了一句“如有疑问请联系帮助中心”。到底触发了哪条规则、哪次请求违规，一个字没提。

![12 月 8 日 OpenAI Trust & Safety 模板拒信截图（案件号已打码）](appeal-rejection-redacted.png)

说真的，Anthropic 恶心归恶心，人家好歹发个公告把红线画出来，不爽还能导出数据走人。OpenAI 这套就很让人无语——一边拿 Codex 订阅送的 API 额度把你引过来用，一边连常规的 eval 都直接按反蒸馏静默永封，封完丢一封模板邮件彻底隐身。是不是故意钓鱼我不敢下定论，但实际体验下来跟钓鱼真没区别。

![Anthropic 12 月 18 日公告与 OpenAI 12 月 5 日封号对比](anthropic-vs-openai-zh.png)

吃一堑长一智吧，现在我直接在仓库的 `src/config/settings.js` 里写死了 `assertAllowedJudge` 校验，禁止把任何 GPT / OpenAI 模型放进 judge 列表，README 顶部也挂了红字警告，省得别人复现的时候跟着炸号。这两家封闭大厂现在看着都不太靠谱，关键评测和日常工作流还是尽量分散到多供应商或开放权重模型上省心。

![12 月 5 日报错终端日志与 settings.js 硬编码拦截 OpenAI 裁判代码](evidence-log-and-guard.png)
