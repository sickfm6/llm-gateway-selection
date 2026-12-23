# LLM Gateway: What One Does, What It Costs, and How to Pick the Right One for Your Stack

An LLM gateway sits between your application and every model provider you use. You send one request in one format; the gateway authenticates, applies your spending and rate policies, picks (or translates to) the right provider, and comes back with the response plus a record of what it cost. Done well, it collapses five provider SDKs, five invoices, and five dashboards into one integration — and gives you a single place to enforce budgets, failover, and access rules.

There are three ways to get one, and they suit different teams: a hosted router you point your existing SDK at, a gateway bundled into an observability platform, or an open-source proxy you self-host. This article walks through how they differ, what the real cost math looks like, and where [Vynaris](https://vynaris.com/?via=i7m8f9h4) — a hosted router priced at provider list price plus a small fee — earns its place and where it doesn't.

If you already know you want a hosted router and just need the numbers, here's the full plan lineup from Vynaris's pricing page:

| Plan | Price | Billing | What's different | Get it |
| --- | --- | --- | --- | --- |
| Prepaid top-up | $20 / $50 / $100 / $250 / $500 | One-time | Router credit that never expires; card or stablecoins | [ Top up and get an API key](https://vynaris.com/?via=i7m8f9h4) |
| S | $20/mo | Monthly | Adds $20 of credit to your balance each renewal | [ Start on S](https://vynaris.com/?via=i7m8f9h4) |
| L | $50/mo | Monthly | $50 credit monthly + hosted uncensored models; XMR payment (+20%) | [ Start on L](https://vynaris.com/?via=i7m8f9h4) |
| XL | $150/mo | Monthly | $150 credit monthly + hosted uncensored models; XMR payment (+20%) | [ Start on XL](https://vynaris.com/?via=i7m8f9h4) |

A few things worth knowing before you pick a row: each renewal adds the stated amount to your normal Vynaris balance, unused credit rolls over, and there are no usage overages — requests simply stop when your balance hits zero. There is no free signup credit, so you fund the account before the first request. The $50 and $150 plans can also be paid in Monero at a 20% surcharge (one month of credit, no renewal), sent straight to Vynaris's wallet and credited after two network confirmations; smaller plans and top-ups are card or stablecoin only, processed through a merchant-of-record partner.

## What a good LLM gateway actually handles

The core job is unification. Most gateways expose an OpenAI-compatible endpoint, so a Chat Completions request can reach an Anthropic model with the gateway translating both directions. You switch providers by changing a model string, not your code. On top of that, the useful ones layer in:

- **Credential vaulting.** Provider keys live with the gateway (or the platform behind it), not scattered through your services.
- **Routing and failover.** When a provider errors or an endpoint goes unhealthy, traffic moves to a backup automatically — ideally without you finding out from a customer.
- **Spend and rate policies.** Per-key, per-model, or per-project token budgets and rate limits, enforced before the request leaves.
- **Observability.** Token counts, latency, error rates, and cost per request — ideally with enough detail to trace a problem back to a specific caller.
- **Caching.** Opt-in response caching can cut costs on repetitive workloads.

One distinction saves confusion: a *gateway* is the governance layer — access, policy, billing, audit. A *router* is the piece that decides which model serves each request. Products combine both, but they solve different problems, and it's worth knowing which one you're actually shopping for.

## The three shapes an LLM gateway comes in

**Hosted routers.** You change a base URL and an API key; the vendor runs the infrastructure and bills you per token. Vynaris is in this category. So is the aptly named open-source LLM Gateway project, which can also be used as a hosted service with an EU endpoint and supports bringing your own provider keys for free. The trade is convenience and a receipt trail versus sending your traffic through a third party.

**Platform-attached gateways.** If your agents already run on a specific stack, the platform's own gateway often makes more sense. LangSmith's LLM Gateway (beta, as of its docs), for example, connects LangChain chat models and Deep Agents to your configured providers, applies model routing, spend limits, rate limits, and data policies, and shows every attempt and policy check in the trace — with violations surfaced in LangSmith Engine for triage. Its request formats (OpenAI Chat Completions, Anthropic Messages, OpenAI Responses) are independent of the provider, so a Chat Completions request can call an Anthropic model. If your whole team lives in LangSmith traces, that integration is worth more than any standalone router's features.

**Self-hosted proxies.** For data-residency requirements or unusual network topologies, running your own gateway is the honest answer. The OpenZiti LLM gateway is a good example of why this category exists: it solves the network problem most proxies ignore — connecting a gateway to GPU boxes behind NAT, exposing it without opening ports (via zrok), and adding identity-based access with virtual API keys that can be restricted to specific models by glob pattern. It also does semantic routing through a classifier cascade when the `model` field is omitted, weighted round-robin load balancing across mixed backends (Ollama, vLLM, llama-server, SGLang in one pool), and Prometheus metrics for requests, tokens, and endpoint health. You give up a hosted dashboard; you keep full control of the traffic path.

One caveat applies across categories, and it comes from network-security analysis rather than any vendor: many gateways don't natively enforce zero trust on LLM traffic, don't offer static egress IPs for allowlisting, and observability often breaks down across multiple teams or microservices. If you're in a regulated industry, check for identity-aware microsegmentation, L3/L4 enforcement that only gateway instances can reach external providers, and immutable audit logs — before you commit.

## The fee math, with real numbers

Vynaris's model is the simplest to check: **provider list price + 3% on your first $500 of monthly usage, then 1%** for the rest of that month. Hosted models bill at published token rates instead of routed rates.

Concretely: spend $300 in a month and the fee is $9, total $309. Spend $2,000 and the fee is $15 + $15 = $30, an effective 1.5%. Every routed request is billed against the model that actually served it, and the response headers plus an exportable ledger show the model, the provider cost, the Vynaris fee, and the final charge.

The savings come not from the fee but from the routing. To use numbers Vynaris publishes (verified against Anthropic's pricing docs as of early December 2026): a Claude Opus 5.5 request of 10,000 input and 1,000 output tokens costs $0.06 at list price. The same request on Haiku 5.5 costs $0.0015 — 40× less. If your traffic mixes genuinely hard calls with classification, extraction, and short answers, sending only the easy calls to a cheaper model is where the money is. The routing fee trims a few percent off that; the model choice does the rest.

What makes this trustworthy rather than a black box is disclosure. Every Vynaris response carries a `vynaris` JSON block with the request ID, the requested model, the served model, the cost in USD, and the direct equivalent — plus `x-vynaris-*` headers. You're never silently downgraded; you can audit request by request whether the router's choice was right. The `auto` model lets the router decide, and per its own documentation, requests only move to a cheaper model when exact-version evaluation evidence clears a configured quality gate, escalating back when smaller models aren't suitable. If you'd rather not route a given call, send an explicit model ID — though note that frontier model names can still be transparently right-sized, with the substitution disclosed in the response.

## The hosted uncensored models (L and XL plans)

The $50 and $150 plans include access to Vynaris's privately hosted, reduced-refusal models, also callable directly at published per-token rates, all with 128K context and billed from the same prepaid balance:

| Model | Input / M tokens | Output / M tokens | ID |
| --- | --- | --- | --- |
| Qwen3.6-35B-A3B-uncensored | $1.00 | $5.00 | `vynaris/qwen3.6-35b-a3b-uncensored` |
| Qwen3.8-27B-uncensored | $1.00 | $7.00 | `vynaris/qwen3.8-27b-uncensored` |
| DeepSeek-V4-Flash-uncensored | $2.00 | $11.00 | `vynaris/deepseek-v4-flash-uncensored` |
| GLM-5.3-uncensored | $5.00 | $20.00 | `vynaris/glm-5.3-uncensored` |

These are not top-ups or the $20 S plan features — they come with the fixed L and XL plans. Vynaris states that prompt and output bodies for these models are never persisted, that it doesn't train on prompt or completion content, and that account and data deletion is available on request. If that use case matters to you, the XMR payment option on the same two plans is clearly aimed at keeping the whole trail private.

## Who should skip Vynaris

Honesty here, because a wrong recommendation costs you a renewal and me a refund:

- **You need an established vendor with a compliance paper trail.** A third-party review from late 2026 describes Vynaris as early-stage (an early beta), notes that the savings figures on its homepage are the vendor's own, and that live routing statistics were still to be published. If your procurement process requires a vendor with a track record and compliance documentation, this isn't it yet.
- **You always need one specific model, guaranteed.** Substitution is disclosed, but it exists. If a hard model guarantee is non-negotiable, buy direct from the provider.
- **You can't route traffic through a third-party gateway** — whether for policy or network reasons. Self-hosting an AGPLv3 gateway or a zero-trust proxy on your own infrastructure is the better answer.
- **You're deep in LangSmith.** The LangSmith LLM Gateway's policy checks in traces and Engine triage will serve your agents better than an external router, even accounting for the fee difference.

## Getting started for $20

The cheapest real test is a $20 prepaid top-up on the [👉 Vynaris pricing page](https://vynaris.com/?via=i7m8f9h4). You create an account, get an API key (keys are 55 characters, prefixed `vyn_sk_live_`, and shown once at creation — save it somewhere safe), point your OpenAI client at `https://api.vynaris.com/v1/chat/completions`, or override the base URL if you're using the Anthropic SDK, and fire a request. A `GET /v1/ping` self-check with your key confirms everything works before you route real traffic. There's even a programmatic path — `POST /v1/accounts` with an email returns a provisional key, verified and funded by a human — if you want to automate onboarding.

Check the `vynaris` block on your first few responses. If the router's choices match your judgment and the receipt math holds against your provider's list prices, scale up to the S plan for steady monthly credit, or to L/XL if you want the hosted models. If they don't, you've spent $20 and an afternoon to find out — which is still cheaper than a month of five-provider invoice archaeology.
