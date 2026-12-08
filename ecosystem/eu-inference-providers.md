---
title: EU Inference Providers for Pi
type: ecosystem
updated: 2026-12-08
sources:
  - pi-models-docs
  - pi-models-configuration
  - scaleway-generative-apis
  - stackit-ai-model-serving
  - mistral-ai
  - mistral-reasoning-docs
  - mistral-regional-inference
  - munito-regions
  - munito-data-privacy
  - munito-gdpr-residency
  - nebius-token-factory
  - tensorix-ai
  - llmbase-ai
  - eurouter-ai
  - inference-eu-provider-directory
  - radius-model-catalog
  - opencode-go-models-dev
  - aurora-inference-docs
  - aurora-site
  - aurora-pricing
  - aurora-legal
  - aurora-pi-guide
  - lowrouter-site
  - lowrouter-pi-package
  - frontiere-eu-providers
tags: [providers, eu, privacy, sovereignty, inference]
---

# EU Inference Providers for Pi

LLM API providers headquartered or hosted in the EU that Pi can reach
through `models.json`, ranked on two axes: privacy (zero data
retention and training policy) first, EU hosting (seat and data center
location, Berlin first) second. Every provider below speaks
OpenAI-compatible Chat Completions unless noted. Anthropic-format
endpoints use the same `models.json` pattern with
`"api": "anthropic-messages"` ([pi-models-configuration]).

**How to read this page.** Prices are per 1M tokens input/output as
listed on 2026-12-08, VAT treatment as noted per provider. Prices move;
confirm at the provider before committing. Claims verified against
provider docs in December 2026 carry an inline citation. Claims carried
over from the internal December 2026 shortlist without re-verification
are labeled `shortlist only`: request the DPA, subprocessor list, and
data center list, and test `base_url` with a model string in Pi before
signing.

## Pi setup pattern

A custom EU endpoint is one `models.json` block ([pi-models-docs]).
`apiKey` accepts `$NAME` environment interpolation, a literal, or a
`!command` ([pi-models-configuration]):

```json
{
  "providers": {
    "munito-eu": {
      "baseUrl": "https://api.eu.munito.ai/inference/v1",
      "api": "openai-completions",
      "apiKey": "$MUNITO_API_KEY",
      "models": [{ "id": "glm-5.3-flash" }]
    }
  }
}
```

Model selects as `munito-eu/glm-5.3-flash` in `/model` or `--model`.
Model IDs come from the provider catalog (usually `GET /v1/models`);
the IDs below are the shortlist spellings, confirm each one live.
To route a built-in provider through a proxy instead, set only its
`baseUrl` and keep its models and auth ([pi-models-docs]).

## Axis 1: privacy ranking

Ordered by strength of the documented retention and training promise,
strongest first.

1. **IONOS AI Model Hub** (shortlist only). Prompt and output never
   logged, never persisted, no training, no subprocessors, EU-only
   staff access, ISO 27001 plus BSI C5. DPA is part of the contract.
2. **Aurora** ([aurora-site], [aurora-legal]). Prompts and outputs
   are never stored, logged, or used for training. Infrastructure
   runs only in the EU (Albi and Champs-sur-Marne in France, Cracow
   in Poland) under French and Polish jurisdiction; the operator
   (Aurora Infrastructure EU sp. z o.o., Poland, KRS 0001166368)
   has no non-EU parent company.
3. **Munito** ([munito-data-privacy], [munito-gdpr-residency]). Zero
   data retention by default: prompts and outputs are processed only
   to answer the request, then removed. No training, no sale. The DPA
   under Art. 28 GDPR forms part of the Terms of Service, no signature
   needed. Regions are separate hosts; only the EU host keeps traffic
   in the EU ([munito-regions]).
4. **Scaleway Generative APIs** ([scaleway-generative-apis]).
   Zero-retention policy, no training, no model-vendor access to
   prompts. Exception is the error case (HTTP 500, kept briefly for
   debugging).
5. **inference.eu** (shortlist only). Contractual EU-only processing
   including failover, no training, one DPA for all models. SOC 2 and
   ISO in progress at shortlist time.
6. **Melious** (shortlist only). No training as an admission
   condition, no content logging. Caveat: the DPA-backed retention
   guarantee holds only on Melious-owned hardware and its dedicated
   shares; partner-routed traffic may log per partner terms.
7. **Mistral La Plateforme** ([mistral-ai]). Zero retention is
   available but gated: pay-as-you-go plans only, stateless API only,
   on application. Default retention otherwise. Training opt-out is
   available.
8. **OVHcloud, STACKIT, T-Systems** (shortlist only, plus
   [stackit-ai-model-serving]). No training per docs, EU hosting, but
   weaker explicit retention wording than ranks 1 to 3. For T-Systems
   this covers only the T-Cloud models; US frontier models are
   forwarded abroad under foreign terms.
9. **Nebius Token Factory** ([nebius-token-factory]). Never trains,
   but zero retention is opt-in at account level. Default retention
   applies (speculative decoding storage). Public endpoints are global
   with no region guarantee; fixed EU region needs Dedicated. US, IL,
   and RS subprocessors under SCC plus DPF.
10. **Powerspring, Verda, TensorX, Kontinent, LLMBase** (shortlist
   only, plus [tensorix-ai], [llmbase-ai]). No training claimed;
   retention details incomplete or unverified at shortlist time.

## Axis 2: EU hosting ranking

Ordered by seat and data center footprint, Berlin first.

1. **Kontinent, Synaptix GmbH, Berlin** (shortlist only). Gateway over
   170 models with dedicated GPUs in EU data centers. Berlin seat is
   the only confirmed one in the survey.
2. **IONOS, Montabaur** (shortlist only). Own data centers in Berlin
   and Frankfurt.
3. **STACKIT, Neckarsulm** ([stackit-ai-model-serving]). Schwarz
   group data centers, region EU01.
4. **T-Systems, Germany** (shortlist only). T Cloud public Germany
   for the T-Cloud models.
5. **Melious, Saarbruecken** (shortlist only). Partner data centers in
   Munich, Frankfurt, Roubaix, Paris, Milan, Dublin, Helsinki,
   Stockholm, plus own capacity.
6. **LLMBase, Eyloo GmbH, Montabaur** ([llmbase-ai]). Data centers in
   DE, FR, FI, NL.
7. **Aurora, Cracow** ([aurora-legal]). Polish operator with
   infrastructure in Cracow plus Albi and Champs-sur-Marne in
   France; data stays in the region selected.
8. **Scaleway and Munito, Paris; Mistral, Paris; OVHcloud, Roubaix**
   ([scaleway-generative-apis], [munito-regions], [mistral-ai]).
   Scaleway serves from Paris, Mistral defaults to EEA with optional
   EU regional endpoints, OVHcloud AI Endpoints serve from Gravelines,
   Munito splits EU and US traffic across separate regional hosts.
9. **TensorX, Dublin; Nebius, Amsterdam; Verda, Helsinki**
   ([tensorix-ai], [nebius-token-factory], shortlist only for Verda
   data centers in FI and IS).
10. **Powerspring, Barcelona; inference.eu** (shortlist only). API and
   infrastructure in the EU, Spanish billing for Powerspring;
   EU contract with euro billing for inference.eu, seat unverified.

## Recommendation for Pi coding

| Need | Pick | Why |
|---|---|---|
| Full model breadth (Muse, Opus, Gemini, GPT-oss, Kimi, GLM, Qwen, DeepSeek) behind one key | inference.eu (shortlist only) | Only surveyed route to Claude Sonnet 5.5, Opus 5, Haiku 5.5 and Gemini 3.8 and 4 Argon with EU-only failover, in OpenAI and Anthropic formats |
| German contract, open models, subscription | Melious (shortlist only) | Saarbruecken seat, OpenAI plus Anthropic formats, 49 EUR/mo Basic or 149 EUR/mo Pro or pay as you go |
| Zero retention default with cheap Anthropic-format models | Munito ([munito-regions]) | EU host, DeepSeek V4.1 at 0.30/1.20 USD, GLM-5.3-Flash at 0.15/0.50 USD, `store` defaults to false |
| Maximum sovereignty, narrow model choice | IONOS, STACKIT, T-Systems | DE seat and DE data centers, no training, OpenAI-compatible; Kimi, Muse, and Gemini missing |
| Price to performance, France | Scaleway, OVHcloud, Mistral EU endpoint | Paris or Gravelines, zero retention (Scaleway) or retention on application (Mistral), OpenAI-compatible |
| Berlin contract plus gateway | Kontinent (shortlist only) | Berlin seat, 170 plus models, one key, dedicated EU GPUs |
| Verified never-store route with a Pi guide | Aurora ([aurora-pi-guide]) | Poland operator, FR plus PL regions, DeepSeek V4.1 Flash at 0.20/0.60 USD, OpenAI format only |
| EU-sovereign default routing with a Pi package | LowRouter ([lowrouter-site]) | French router, EU-sovereign routes ranked first, pass-through EUR pricing plus top-up fee, `pi install npm:@lowrouter/pi-provider` |

## Coding-model prices per 1M tokens

Shortlist prices as listed on 2026-12-08. Currency as billed (VAT
handling differs; confirm at checkout).

| Model | Scaleway | Mistral | T-Systems | Melious | Munito EU | Powerspring | Verda |
|---|---|---|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | 0.60/1.80 EUR | 0.30/1.20 USD | 0.30/1.20 EUR | 0.30/1.20 EUR | 0.30/1.20 USD | 0.19/0.57 EUR | 0.075/0.30 USD promo |
| GLM-5.3 / Flash | 1.80/5.50 EUR | 1.40/4.40, Flash 0.15/0.50 USD | 1.40/4.40 EUR | 1/3, Flash 0.10/0.40 EUR | Flash 0.15/0.50 USD | Flash 0.09/0.33 EUR | 5.4 at 0.98/3.08 USD promo |
| Qwen3.8-27B | 0.60/3.30 EUR | shortlist only | 0.50/2.50 EUR | 0.40/2.40 EUR | 0.20/2.70 USD | 0.09/0.38 EUR | shortlist only |
| Kimi K2.6 / K3 | shortlist only | shortlist only | shortlist only | K2.6 1/4.45 EUR | shortlist only | shortlist only | K3.1 Pro 1.90/9.50 USD |
| Mistral Small / Codestral | Small 3.2 incl. | Small 4 0.15/0.60, Codestral 0.30/0.90 USD | Small 4 0.60/1.20 EUR | Small 4 0.20/0.70 EUR | Kolibri instead of Mistral | shortlist only | shortlist only |

IONOS lists Qwen3.8-27B at 0.45/2.70 USD, Qwen3.5-397B at 0.67/4.00
USD, and Mistral Small 24B at 0.11/0.33 USD (shortlist only).
STACKIT lists Llama 3.3 70B at 0.45/0.65 EUR among 0.02 to 1.50 EUR
per 1M input across its catalog (shortlist only). OVHcloud lists
Qwen3.6-35B and DeepSeek V4.1 Flash around 0.30 to 0.43 input
depending on source (shortlist only, pricing per model unverified).
Aurora lists DeepSeek V4.1 Flash at 0.20/0.60 USD, DeepSeek V4 Pro at
1.00/2.00 USD, GLM 5.2 at 1.00/3.00 USD, and Kimi K3 at 2.85/14.25 USD
(rates published September 2026, [aurora-pricing]). LowRouter passes through
provider list prices in EUR plus a 6.5 percent plus 0.50 EUR top-up fee in the
EU; its EU-sovereign GLM-5.3 Flash routes run 0.44 to 0.50 EUR per 1M output
([lowrouter-site]).

## Provider setup notes

Base URLs below are verified only where cited. Pair each with the
model ID from the provider catalog.

- **Munito EU.** OpenAI base `https://api.eu.munito.ai/inference/v1`,
  Anthropic base `https://api.eu.munito.ai/inference`
  ([munito-regions]). Same key and code across regions; the base URL
  picks the region. `"api": "openai-completions"` or
  `"api": "anthropic-messages"`.
- **Mistral EU endpoint.** Regional inference is an optional service
  with dedicated EU endpoints using the same API surface as the
  default endpoint ([mistral-regional-inference]). Default storage is
  EEA; the US endpoint is opt-in. Apply for zero retention
  separately; it covers pay-as-you-go stateless calls only.
- **Mistral Large 4 thinking params.** Large 4 accepts
  `reasoning_effort` of `low`, `medium`, and `high`, and rejects
  `none` with HTTP 400; omitting the parameter defaults to high
  ([mistral-reasoning-docs]). This holds on the EU regional endpoint
  because it serves the same API ([mistral-regional-inference]).
  Rejections reported on third-party EU hosts are per-host
  restrictions, not Mistral behavior. In Pi, map thinking levels to
  those three strings via `thinkingLevelMap` on a `reasoning: true`
  model, and never map a level to `none`
  ([pi-models-configuration]). Assembled from docs, not run end to
  end against the EU endpoint here.
- **Scaleway, STACKIT, OVHcloud, Nebius, IONOS, T-Systems.**
  OpenAI-compatible; `models.json` with provider `baseUrl` and model
  IDs from each catalog ([scaleway-generative-apis],
  [stackit-ai-model-serving], [nebius-token-factory]). Nebius public
  endpoints carry no region guarantee; sensitive use needs Dedicated
  EU plus account-level zero retention.
- **Aurora.** Base URL `https://ai.aur.lu/v1` (already ends in `/v1`),
  `"api": "openai-completions"`, model IDs exactly as the catalog returns
  them including the author prefix (`deepseek/deepseek-v4-flash`)
  ([aurora-pi-guide]). Aurora documents its own Pi guide with this
  `models.json` shape plus `authHeader: true`. No Anthropic Messages
  and no OpenAI Responses support, so Anthropic-format models are
  unreachable here ([aurora-inference-docs]).
- **LowRouter.** Base URL `https://api.lowrouter.ai/v1`,
  `"api": "openai-completions"`, one key. Model strings are provider
  namespaced (`z-ai/glm-5.3-flash`) or `auto/` prefixed for ranked
  routing; the default ranking prefers EU-sovereign routes first
  ([lowrouter-site]). A Pi provider package exists:
  `pi install npm:@lowrouter/pi-provider` ([lowrouter-pi-package]).
  Prompts are not stored, only per-request metadata kept 90 days; the
  DPA is still a draft, so request it before signing.
- **inference.eu, Melious, Powerspring, Verda, TensorX, Kontinent,
  LLMBase.** OpenAI-compatible (Melious and Verda also
  Anthropic-format) per the shortlist; confirm base URL, model
  string, and API format live before configuring.

## OpenCode Go and Radius: no new EU rows

Both were checked for EU-relevant additions beyond the shortlist on
2026-12-08. Neither adds one.

- **OpenCode Go** serves 48 models from a single US endpoint
  (`https://opencode.ai/inference/go/openai/v1`) with no EU residency
  option stated ([opencode-go-models-dev]). The catalog now includes
  the shortlist weights themselves (GLM-5.2, GLM-5.3, GLM-5.4,
  Qwen3.8-flash and Qwen3.8-max, Qwen4-max, Kimi K3 and K3.1 Pro,
  DeepSeek V4.1-flash, MiniMax M3 and M4, Muse Spark, MiMo V2.5 and
  V2.6, LongCat, Hy4, Step 5), plus Claude Haiku 5.5 and Gemini 4
  Argon. Same weights, US host: relevant as a price anchor, not as an
  EU route.
- **Radius** (Earendil's Pi gateway) routes inference through
  OpenRouter and publishes a per-model data policy with training and
  retention columns, where zero retention is explicit per model
  ([radius-model-catalog]). Radius itself keeps prompts only in
  short-lived in-memory cache and never trains. Organization owners
  can restrict models to zero-retention ones on the Privacy page. No
  EU residency claim appears on the catalog page, so Radius is a
  privacy-filtering route, not an EU-hosting route.

## Before signing

Unverified at shortlist time: inference.eu seat, TensorX model and
API list, Verda retention and training clause, OVHcloud explicit
retention wording, IONOS and STACKIT DeepSeek, GLM, and Kimi coverage.
Candidates not yet ranked, found in a December 2026 comparison
([frontiere-eu-providers]) and not verified against their own docs
here: Berget AI (Sweden), Regolo.ai (Italy), Nextbit (Spain, EU
endpoint), AKI.IO (Berlin), Infomaniak (Switzerland), Eden AI and
Cortecs (routers), GreenPT, evroc, and Infercom (compute owners
behind router routes). The same comparison keeps Gcore and Koyeb out
of pay-per-token scope (dedicated GPU only).
Request the DPA, subprocessor list, and data center list, and test the
endpoint in Pi first.

## See also

- [Provider Extensions](provider-extensions.md): Pi extensions for
  OpenCode Zen and Go, Nebius Token Factory, EUrouter ([eurouter-ai]),
  and the extension gap for other EU providers
- [How to Evaluate a Pi Extension](../references/evaluation.md): the
  live-signal recipes this page omits by design
- [EU LLM provider directory](https://inference.eu/ai-providers/):
  independent sovereignty comparison across 25 providers
  ([inference-eu-provider-directory])
