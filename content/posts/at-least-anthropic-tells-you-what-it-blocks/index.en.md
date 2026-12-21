---
layout: post
comments: true
title: 'At least Anthropic tells you what it blocks'
excerpt: 'After paying OpenAI $1,520 over 10 months, I used official Codex promo API credits to run an open-source LLM-as-a-Judge eval. Four minutes in: permanent HTTP 429 access_terminated, followed by a canned rejection closing all appeals.'
description: 'After paying OpenAI $1,520 over 10 months, I used official Codex promo API credits to run an open-source LLM-as-a-Judge eval. Four minutes in: permanent HTTP 429 access_terminated, followed by a canned rejection closing all appeals.'
categories: AI
date: '2026-12-21T11:30:00+08:00'
draft: false
cover:
  image: posts/at-least-anthropic-tells-you-what-it-blocks/anthropic-vs-openai-en.png
  relative: false
  alt: 'Comparison table between Anthropic Dec 18 policy and OpenAI Dec 5 account termination.'
  caption: 'Anthropic publishes the boundary; OpenAI terminates silently and closes the door.'
images:
  - posts/at-least-anthropic-tells-you-what-it-blocks/anthropic-vs-openai-en.png
---

Verne’s [*Goodbye, Anthropic*](https://verne.sh/goodbye-anthropic/) is #1 on Hacker News today, and half the thread is some version of *"easy to switch when OpenAI has Astra."* Quick disclaimer up front: I can't stand Anthropic either and won't touch their products. I'm not writing this to defend them—just sharing what happened to my OpenAI account two weeks ago before anyone moves their evals over.

Over the past ten months, I paid OpenAI $1,520 in personal subscriptions: one month at $20, three months at $100, and six months at $200. On December 5, I used the official promotional API credits bundled with my Codex subscription on the standard `https://api.openai.com/v1/chat/completions` endpoint (`gpt-6.2-astra`) to run a Promptfoo pairwise benchmark for an open-source skill repo I maintain ([cooperative-answering](https://github.com/Kuro96/cooperative-answering), benchmark repo [here](https://github.com/Kuro96/cooperative-answering-benchmark)).

Nothing exotic—just standard LLM-as-a-Judge comparing anonymized model outputs against a public rubric and returning a small JSON verdict (`winner` and `reason`). No model training, no distillation. The same run used three judges concurrently (`gpt-6.2-astra`, `deepseek-flash`, and `models-gemini-4-neon`) across 1,782 total votes at shared concurrency 24. DeepSeek and Gemini ran through without a hitch. About four minutes in, around `100/1782` total votes (roughly 33 to 50 requests hitting OpenAI), the terminal filled with red:

```text
API call error: HttpRateLimitError: Quota exceeded: HTTP 429 Too Many Requests (code: access_terminated)
```

Not `rate_limit_exceeded`, no backoff, no warning, no fallback. Just permanent account suspension, wiping out ten months of history and the remaining credits. *(Quick note so nobody gets tripped up reading the git log: an earlier commit had an unused `codex-sub` consumer-OAuth adapter that I removed for ToS compliance in `b60c8b6` before appealing. The Dec 5 run used only a standard API key against `/v1/chat/completions`.)*

On December 7, I filed an appeal with the full timeline, error logs, and links to both public GitHub repos. The next afternoon (December 8, 2:34 PM), `trustandsafety@tm.openai.com` replied with a form letter saying that after careful review they were upholding the suspension and would not consider any further appeals—followed right below the signature by *"If you have any questions, please contact us through the Help Center."* No rule cited, no log referenced.

![Dec 8, 2026 canned appeal rejection email from OpenAI Trust & Safety (case ID redacted)](appeal-rejection-redacted.png)

Anthropic’s paternalism is obnoxious and I refuse to use them, but at least they post a blog explaining what they're blocking and let you export your data on the way out. OpenAI dangles promotional Codex API credits to get you running on the API, permabans a $1,520 account four minutes into an ordinary eval, and hides behind an automated email closing the case. I can't prove intent, obviously, but from the receiving end it feels indistinguishable from a honeypot.

![Comparison between Anthropic Dec 18 public policy and OpenAI Dec 5 silent ban](anthropic-vs-openai-en.png)

Lesson learned. I ended up hardcoding `assertAllowedJudge` in `src/config/settings.js` and adding a red warning at the top of the README to block any GPT/OpenAI model from being used as a judge, just so nobody else burns their account reproducing the benchmark. If you rely on evals or automated workflows, neither of these two looks safe to bet on—multi-provider and open-weight models handled the exact same run fine.

![Verbatim Dec 5 terminal log alongside settings.js hardcoded OpenAI judge blocklist](evidence-log-and-guard.png)
