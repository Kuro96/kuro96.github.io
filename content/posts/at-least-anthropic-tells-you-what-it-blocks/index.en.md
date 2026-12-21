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

Everyone on Hacker News is angry at Anthropic today. Verne’s [*Goodbye, Anthropic*](https://verne.sh/goodbye-anthropic/) hit the front page after Anthropic announced it will block LLM pretraining work on its next Opus model. Half the comments say some version of *“easy to leave when OpenAI has Astra.”*

To be clear: this is not a defense of Anthropic. I find their paternalistic, controlling behavior intolerable and refuse to touch their products. The point is that fleeing one hostile gatekeeper straight into OpenAI is just trading an overt wall for a silent guillotine.

Before you move your workflow to OpenAI, consider how the other side actually operates.

Over the past ten months, I paid OpenAI **$1,520** in personal subscriptions: one month at $20, three months at $100, and six months at $200. My Codex subscription also came with official promotional API credits.

On December 5, 2026, I used those promotional credits through the standard official endpoint (`https://api.openai.com/v1/chat/completions`, model `gpt-6.2-astra`) to run an open-source benchmark for my agent communication skill ([cooperative-answering](https://github.com/Kuro96/cooperative-answering), benchmark repo [here](https://github.com/Kuro96/cooperative-answering-benchmark)).

The workload was textbook LLM-as-a-Judge: a Promptfoo pairwise evaluator comparing anonymized outputs against a public rubric and returning a small JSON verdict (`winner` and `reason`). Zero model training. Zero distillation. I ran three judges concurrently in the exact same run—`gpt-6.2-astra`, `deepseek-flash`, and `models-gemini-4-neon`—at shared concurrency 24 across 1,782 total votes.

DeepSeek and Gemini processed normally. Four minutes in—around 100 out of 1,782 total votes (roughly 33 to 50 requests to OpenAI)—OpenAI stopped answering. Not a `rate_limit_exceeded` backoff. Not a visible refusal with a fallback model. Straight to permanent termination:

```
API call error: HttpRateLimitError: Quota exceeded: HTTP 429 Too Many Requests (code: access_terminated)
```

No warning. No rule cited. No way to throttle down and comply. The account, ten months of paid history, and the remaining credits were gone.

On December 7, I filed an appeal with full transparency: account details, exact timestamps, request format, and links to both public GitHub repositories so a reviewer could inspect every prompt and line of code.

> **Transparency note on git history:** Commit `b60c8b6` in the benchmark repo removed an unused consumer-OAuth adapter (`codex-sub`) for ToS compliance before the appeal. That adapter was never used in the December 5 run—the termination happened strictly on a standard official API key calling `/v1/chat/completions`.

On December 8 at 2:34 PM, `trustandsafety@tm.openai.com` sent the entirety of OpenAI’s response:

> Thank you for appealing the decision to suspend your account access. After careful review of your account, we uphold our decision to suspend your access. We will not consider any further appeals in this case.

In the email footer, right below closing all further appeals forever, OpenAI’s template still adds: *“If you have any questions, please contact us through the Help Center.”*

![OpenAI Trust and Safety rejection email dated Dec 8, 2026 upholding account suspension and declining further appeals.](appeal-rejection-redacted.png)

*Dec 8, 2026 — Next-day canned rejection from trustandsafety@tm.openai.com (case ID redacted). Zero rule or log cited.*

## Visible wall vs. silent guillotine

![Comparison table between Anthropic Dec 18 policy and OpenAI Dec 5 account termination.](anthropic-vs-openai-en.png)

*Anthropic publishes the boundary; OpenAI terminates silently and closes the door.*

This also shows what OpenAI’s “Codex subscription API credits” turn into in practice. OpenAI uses promotional credits to pull heavy users onto the API, then pairs them with a hair-trigger anti-distillation classifier that mistakes ordinary pairwise evaluation—a pattern OpenAI’s own ecosystem promotes—for competitive distillation. Whether intentional or purely negligent, promotional credits function as a **de facto honeypot**: accept the free credits, run a standard developer eval, lose a $1,520 account in four minutes, and receive a bot template that closes the case.

Anthropic’s paternalism is loud and infuriating, which at least lets you see the fence and walk away with your data. OpenAI’s enforcement is a silent guillotine—and after it drops, nobody answers the phone.

## Aftermath

I had to hardcode a validator (`assertAllowedJudge` in `src/config/settings.js`) rejecting any GPT/OpenAI model in the judge list and put a red warning banner at the top of the benchmark README so other developers don’t burn their accounts reproducing my results.

![Dec 5 pairwise.js terminal log showing HTTP 429 access_terminated alongside assertAllowedJudge code blocking OpenAI judges.](evidence-log-and-guard.png)

*Top: verbatim Dec 5 run log across three concurrent judges. Bottom: hardcoded guard added to prevent other users from hitting the same ban.*

The takeaway: do not trust either closed gatekeeper with critical workflows. Use open-weight models and multi-provider alternatives with portable credentials and data instead.

---

Repos: [cooperative-answering](https://github.com/Kuro96/cooperative-answering) · [benchmark](https://github.com/Kuro96/cooperative-answering-benchmark)

Published 2026-12-21
