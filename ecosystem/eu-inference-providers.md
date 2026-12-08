---
title: EU Inference Providers for Pi
type: ecosystem
updated: 2026-12-08
sources:
  - pi-models-docs
  - pi-models-configuration
  - scaleway-generative-apis
  - scaleway-pricing
  - stackit-ai-model-serving
  - stackit-ai-docs
  - stackit-imprint
  - mistral-ai
  - mistral-reasoning-docs
  - mistral-regional-inference
  - mistral-pricing
  - mistral-codestral-model
  - munito-regions
  - munito-data-privacy
  - munito-gdpr-residency
  - munito-pricing
  - nebius-token-factory
  - tensorx-home
  - tensorx-trust
  - llmbase-eyloo
  - llmbase-docs-models
  - llmbase-services
  - eurouter-ai
  - eurouter-models
  - eurouter-pricing
  - eurouter-terms
  - eurouter-privacy
  - eurouter-dpa
  - ionos-model-hub
  - ionos-data-handling
  - ionos-impressum
  - ionos-price-list
  - ovhcloud-catalog
  - ovhcloud-docs-capabilities
  - ovhcloud-docs-catalog-api
  - ovhcloud-terms
  - t-systems-docs
  - t-systems-models
  - melious-home
  - melious-pricing
  - melious-dpa
  - powerspring-home
  - powerspring-about
  - powerspring-data-protection
  - kontinent-gateway
  - kontinent-about
  - kontinent-trust
  - kontinent-pricing
  - inference-eu-home
  - inference-eu-models
  - inference-eu-api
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
  - aki-io
  - aki-io-models
  - aki-io-pricing
  - aki-io-openai-compat
  - aki-io-dpa
  - aki-io-imprint
  - aki-io-berlin
  - kontinent-docs-quickstart
  - kontinent-docs-models
  - kontinent-imprint
  - kontinent-ranking
tags: [providers, eu, privacy, sovereignty, inference]
---

# EU Inference Providers for Pi

LLM API providers headquartered or hosted in the EU that Pi can reach
through `models.json`, ranked on two axes: privacy (zero data
retention and training policy) first, EU hosting (verifiable seat,
data center location, and contractual terms) second. Every provider
below speaks OpenAI-compatible Chat Completions unless noted.
Anthropic-format endpoints use the same `models.json` pattern with
`"api": "anthropic-messages"` ([pi-models-configuration]).

Providers sit in two groups by operating model.
[Group A: native EU providers](#group-a-native-eu-providers) are
EU-seated operators serving from EU infrastructure (including the
EU-operated gateway Kontinent). [Group B: routers and gateways with
EU endpoints](#group-b-routers-and-gateways-with-eu-endpoints) offer
one key across many models and are ranked on their EU routing
posture. Each group carries its own ranking on both axes. The
[recommendation table](#recommendation-for-pi-coding) names the group
for each pick.

**How to read this page.** Prices are per 1M tokens input/output as
listed on 2026-12-08, VAT treatment as noted per provider. Prices move;
confirm at the provider before committing. Every row below is verified
against the provider's own docs as of December 2026 and carries inline
citations. In the price table, `n.a.` means the model is not in the
provider's published catalog as checked on 2026-12-08. Two gaps are
flagged inline rather than hidden: inference.eu publishes no seat,
no imprint, and no per-model prices; without an identifiable operator
its contractual promises cannot be checked, so treat it as unverified
regardless of its model breadth. LLMBase publishes no retention
statement on its public pages.

## Contents

- [Pi setup pattern](#pi-setup-pattern)
- [Group A: native EU providers](#group-a-native-eu-providers)
  - [A.1 privacy ranking (native)](#a1-privacy-ranking-native)
  - [A.2 EU hosting ranking (native)](#a2-eu-hosting-ranking-native)
- [Group B: routers and gateways with EU endpoints](#group-b-routers-and-gateways-with-eu-endpoints)
  - [B.1 privacy ranking (routers)](#b1-privacy-ranking-routers)
  - [B.2 EU hosting ranking (routers)](#b2-eu-hosting-ranking-routers)
- [Recommendation for Pi coding](#recommendation-for-pi-coding)
- [Coding-model prices per 1M tokens](#coding-model-prices-per-1m-tokens)
- [Provider setup notes](#provider-setup-notes)
- [OpenCode Go and Radius: no new EU rows](#opencode-go-and-radius-no-new-eu-rows)
- [Before signing](#before-signing)
- [See also](#see-also)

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
the IDs below are the catalog spellings, confirm each one live.
To route a built-in provider through a proxy instead, set only its
`baseUrl` and keep its models and auth ([pi-models-docs]).

## Group A: native EU providers

EU-seated operators serving from EU infrastructure, ranked on both
axes, strongest first.

### A.1 privacy ranking (native)

Ordered by strength of the documented retention and training promise.

1. **IONOS AI Model Hub** ([ionos-data-handling], [ionos-model-hub]).
   Prompts and outputs are never logged, never written to persistent
   storage, never used for training, and never disclosed to model
   makers. No subprocessors are engaged, access is restricted to
   EU-based staff, and the service sits in ISO 27001 plus BSI C5
   scope. The DPA is part of the contract and needs no separate
   signature.
2. **Munito** ([munito-data-privacy], [munito-gdpr-residency]). Zero
   data retention by default: prompts and outputs are processed only
   to answer the request, then removed. No training, no sale. The DPA
   under Art. 28 GDPR forms part of the Terms of Service, no signature
   needed. Regions are separate hosts; only the EU host keeps traffic
   in the EU ([munito-regions]).
3. **AKI.IO, Trust Levels 4 and 5** ([aki-io], [aki-io-dpa]).
   TL5 keeps processing in Germany with a German operator, TL4 in the
   EU/EEA with an EU/EEA controller; both tiers carry zero data
   retention, no training on customer data, and a DPA under Art. 28
   GDPR with a sub-processor annex. Keys enforce a minimum Trust
   Level and requests below it are blocked, with no silent fallback to
   another model or provider ([aki-io], [aki-io-berlin]). TL5 additionally
   supports Sec. 203 StGB workflows through a separate confidentiality
   addendum. Lower tiers (TL0 to TL2) permit global processing under
   provider terms, so pin keys to TL4 or TL5.
4. **TensorX** ([tensorx-trust]). Prompts and completions are held in
   volatile memory only for the lifetime of the request and are never
   stored, logged, or used for training; only account, usage, billing,
   and security metadata is kept. Serving runs on its own GPU
   infrastructure in Dublin and Helsinki. TensorX is an Irish company
   operating as GDPR processor, and its DPA is auto-included in the
   terms with no signature needed.
5. **Scaleway Generative APIs** ([scaleway-generative-apis]).
   Zero-retention policy, no training, no model-vendor access to
   prompts. Exception is the error case (HTTP 500, kept briefly for
   debugging).
6. **inference.eu** ([inference-eu-home], [inference-eu-models],
   [inference-eu-api]). WARNING: no seat, imprint, or operator is
   published anywhere on its site; contractual promises (EU-only
   processing including failover, never used for training, one DPA,
   euro billing, OpenAI plus Anthropic formats) are unverifiable
   without an identifiable counterparty. Do not sign based on this
   row alone. SOC 2 Type II is in observation and ISO 27001 in
   progress, as stated on its homepage.
7. **Kontinent** ([kontinent-trust], [kontinent-docs-models],
   [kontinent-ranking]). The gateway persists no prompts or responses,
   only billing metadata (timestamp, model, tokens, cost, latency).
   Downstream retention follows the selected provider, as with any
   router, but every model carries machine-readable `zdr` (`default`,
   `partial`, `none`) and `no_training` flags via `GET /v1/models`,
   and the Trust Center rates each provider on contractual evidence
   only. A DPA under Art. 28 GDPR with TOM annex (AVV) is part of the
   contract documents ([kontinent-trust]).
8. **Melious** ([melious-home], [melious-dpa]). Never trained on
   customer data; EU data centres with EU-only failover. The DPA's
   zero-retention clause covers only Melious-operated servers and
   specifically marked Annex 4 providers; it does not apply to other
   subprocessors.
9. **Mistral La Plateforme** ([mistral-ai]). Zero retention is
   available but gated: pay-as-you-go plans only, stateless API only,
   on application. Default retention otherwise. Training opt-out is
   available.
10. **OVHcloud, STACKIT, T-Systems** ([ovhcloud-docs-capabilities],
    [stackit-ai-model-serving], [t-systems-docs]). No training on
    customer data, EU hosting, but weaker explicit retention wording
    than ranks 1 to 9. For T-Systems this covers only the T Cloud
    models; partner models from OpenAI, Anthropic, and Google run on
    the providers' own infrastructure under foreign terms.
11. **Powerspring, LLMBase** ([powerspring-data-protection],
    [llmbase-services]). Powerspring stores no request or answer
    content and keeps only billing and support metadata, never trains,
    and puts its DPA in its terms; zero retention holds on most
    requests rather than all. LLMBase is a German company serving from
    ISO 27001 data centres with no training and a DPA included; no
    retention statement was found on its public pages.

### A.2 EU hosting ranking (native)

Ordered by verifiable EU posture (seat plus data center location
plus contractual terms), strongest first.

1. **IONOS, Montabaur** ([ionos-impressum], [ionos-data-handling]).
   Contracting company IONOS Cloud GmbH; inference in its own German
   data centres.
2. **STACKIT, Bad Friedrichshall** ([stackit-imprint],
   [stackit-ai-model-serving]). Schwarz Digits Cloud; shared-model
   region EU01; data hosted exclusively in Europe.
3. **TensorX, Dublin and Helsinki** ([tensorx-trust]). Irish company
   serving from its own GPUs in Dublin and Helsinki.
4. **Scaleway, Paris** ([scaleway-generative-apis]). Serves from
   Paris.
5. **OVHcloud, Roubaix** ([ovhcloud-terms]). French (Roubaix)
   company, hosting in the EU.
6. **Melious, Saarbruecken** ([melious-dpa], [melious-home]).
   DPA seat Saarbruecken; processing in Germany, the EU, or the EEA
   across EU data centres with EU-only failover.
7. **AKI.IO, Berlin** ([aki-io-imprint], [aki-io-dpa]). AKI.IO GmbH,
   Berlin (Charlottenburg HRB 281336 B); TL5 routes run on AKI.IO
   operated infrastructure in German data centres (ISO 27001), TL4 and
   TL3 in the EU/EEA ([aki-io], [aki-io-models]). Lower tiers permit
   global processing, so hosting follows the pinned Trust Level.
8. **LLMBase, Eyloo GmbH, Montabaur** ([llmbase-eyloo],
   [llmbase-services]). German company, hosting in Germany, ISO 27001
   data centres.
9. **Kontinent, Synaptix GmbH, Berlin** ([kontinent-imprint],
   [kontinent-trust]). Berlin seat (Charlottenburg HRB 263941 B);
   platform in Frankfurt (eu-central-1), inference in EU data centres
   across 14 providers ([kontinent-gateway], [kontinent-about]). The
   catalog serves EU regions only, mixing EU-owned (`strict`) and
   hyperscaler EU-region (`pragmatic`) routes ([kontinent-docs-models]).
10. **Mistral, Paris** ([mistral-ai]). French company; default storage
    is EEA with optional EU regional endpoints.
11. **Munito, Paris** ([munito-regions]). Splits EU and US traffic
    across separate regional hosts; only the EU host keeps traffic in
    the EU.
12. **T-Systems, Germany** ([t-systems-docs], [t-systems-models]).
    Open models on T Cloud in Germany; partner models run on provider
    infrastructure.
13. **Powerspring, Barcelona** ([powerspring-about],
    [powerspring-home]). Built by Poolside Ventures in Barcelona with
    Spanish invoicing and EU VAT handling.
14. **inference.eu, seat unpublished** ([inference-eu-home]).
    Bills in euros on a European contract with EU data centres and
    EU-only failover; it publishes no seat on its public pages.

## Group B: routers and gateways with EU endpoints

One key across many models, routed through EU endpoints, ranked on
both axes, strongest first.

### B.1 privacy ranking (routers)

Ordered by strength of the documented retention and training promise.
As with any router, downstream retention follows the selected
provider unless the router re-hosts the weights.

1. **Aurora** ([aurora-site], [aurora-legal]). Prompts and outputs
   are never stored, logged, or used for training. Infrastructure
   runs only in the EU (Albi and Champs-sur-Marne in France, Cracow
   in Poland) under French and Polish jurisdiction; the operator
   (Aurora Infrastructure EU sp. z o.o., Poland, KRS 0001166368)
   has no non-EU parent company.
2. **EUrouter** ([eurouter-terms], [eurouter-privacy],
   [eurouter-dpa]). All processing takes place exclusively in the
   EU/EEA. Zero retention of request and response content applies by
   default; only billing and operation metadata is kept. Input data is
   never used to train models. The DPA is integral to the agreement
   with a public sub-processor list and an objection right.
3. **LowRouter** ([lowrouter-site]). Prompts are not stored, only
   per-request metadata kept 90 days; the DPA is still a draft, so
   request it before signing.

### B.2 EU hosting ranking (routers)

Ordered by verifiable EU posture (seat plus endpoint location plus
contractual terms), strongest first.

1. **EUrouter, Amsterdam** ([eurouter-terms]). EUrouter B.V. of
   Amsterdam (KvK 42054357); all processing exclusively in the
   EU/EEA across 175 routed models.
2. **Aurora, Cracow** ([aurora-legal]). Polish operator with
   infrastructure in Cracow plus Albi and Champs-sur-Marne in
   France; data stays in the region selected.
3. **LowRouter, France** ([lowrouter-site]). French router;
   EU-sovereign routes ranked first, pass-through EUR pricing plus
   top-up fee.
4. **Nebius, Amsterdam** ([nebius-token-factory]). Amsterdam seat, EU data centers; Dedicated EU capacity available. Ranked low: public endpoints carry no region guarantee, zero retention is opt-in, default retention applies.

## Recommendation for Pi coding

Group A is native EU providers, group B routers and gateways; both
groups carry their own two-axis rankings above.

| Need | Group | Pick | Why |
|---|---|---|---|
| Full model breadth (Claude, Gemini, Kimi, GLM, Qwen, DeepSeek) behind one key | A | inference.eu ([inference-eu-models]) | Only surveyed route to Claude Sonnet 5.5, Opus 5, Haiku 5.5, Gemini 3.8 Flash, and Gemini 4 Argon with EU-only failover, in OpenAI and Anthropic formats; pricing via sales, no public per-model prices |
| Wide catalog behind one EU key, Berlin contract | A | Kontinent ([kontinent-gateway]) | 170 plus models across 14 providers on one key with euro per-1M billing; cascade routing starts at the cheapest tier and escalates on a check failure, with same-level failover; gateway stores no prompts, per-model `zdr` and `no_training` flags via `GET /v1/models`, DPA under Art. 28 part of the contract |
| German-hosted open weights, euro prepaid, no subscription | A | AKI.IO ([aki-io]) | Berlin seat; TL5 German data centres and TL4 EU/EEA routes with zero retention, no training, and an Art. 28 DPA; pin API keys to TL4 or TL5; OpenAI plus Anthropic formats, DeepSeek V4.1 Flash TL5 at 0.25/1.00 EUR per 1M |
| German contract, open models, subscription | A | Melious ([melious-pricing]) | Saarbruecken seat, OpenAI plus Anthropic formats, 49 EUR/mo Basic or 149 EUR/mo Pro or pay as you go |
| Zero retention default with cheap Anthropic-format models | A | Munito ([munito-regions]) | EU host, DeepSeek V4.1 Flash 1017 at 0.30/1.20 USD, GLM-5.3-Flash at 0.15/0.50 USD, `store` defaults to false |
| Maximum sovereignty, narrow open-model choice | A | IONOS, STACKIT | DE seat and DE data centres, no training, OpenAI-compatible ([ionos-data-handling], [stackit-ai-model-serving]); Kimi, Muse, and Gemini are missing from both catalogs as checked |
| German contract with frontier partners | A | T-Systems ([t-systems-docs]) | T Cloud Germany for open models; partner OpenAI, Anthropic, and Google models on provider infrastructure; plans from 1,000 EUR/month minimum |
| Price to performance, France | A | Scaleway, OVHcloud, Mistral EU endpoint | Paris or EU hosting, zero retention (Scaleway) or retention on application (Mistral), OpenAI-compatible |
| Verified EU-only router with DPA | B | EUrouter ([eurouter-dpa]) | Amsterdam operator, 175 models routed through EU/EEA infrastructure, zero retention default, no training, OpenAI-compatible; per-plan markup over provider list prices |
| Verified never-store route with a Pi guide | B | Aurora ([aurora-pi-guide]) | Poland operator, FR plus PL regions, DeepSeek V4.1 Flash at 0.20/0.60 USD, OpenAI format only |
| EU-sovereign default routing with a Pi package | B | LowRouter ([lowrouter-site]) | French router, EU-sovereign routes ranked first, pass-through EUR pricing plus top-up fee, `pi install npm:@lowrouter/pi-provider` |

## Coding-model prices per 1M tokens

Prices as listed on 2026-12-08. Currency as billed (VAT
handling differs; confirm at checkout). Each column's figures are
sourced in the paragraphs below the table. `n.a.` means the model is
not in the provider's published catalog as checked. Column sources:
Scaleway ([scaleway-pricing]), Mistral ([mistral-pricing], Codestral
[mistral-codestral-model]), T-Systems ([t-systems-models]), Melious
([melious-pricing]), Munito EU ([munito-pricing]), Powerspring
([powerspring-home]). IONOS, STACKIT, OVHcloud, Aurora, LowRouter,
AKI.IO, and inference.eu figures are in the paragraphs below.

| Model | Scaleway | Mistral | T-Systems | Melious | Munito EU | Powerspring |
|---|---|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | 0.60/1.80 EUR | 0.30/1.20 USD | 0.30/1.20 EUR | 0.30/1.20 EUR | 0.30/1.20 USD | 0.19/0.57 EUR |
| GLM 5.3 / 5.4 / Flash | 5.3 at 0.60/5.50 EUR | 5.4 and 5.3 at 1.40/4.40, Flash 0.15/0.50 USD | 5.4 at 1.40/4.40 EUR | 5.3 at 1/3, Flash 0.10/0.40 EUR | Flash 0.15/0.50 USD | Flash 0.09/0.33 EUR |
| Qwen3.8-27B | 0.60/3.30 EUR | n.a. | 0.50/2.50 EUR | 0.40/2.40 EUR | 0.20/2.70 USD | 0.09/0.38 EUR |
| Kimi K2.6 / K3 | n.a. | n.a. | n.a. | K2.6 1/4.45 EUR | n.a. | n.a. |
| Mistral Small / Codestral | Small 0.15/0.35 EUR | Small 4 0.15/0.60, Codestral 0.30/0.90 USD | Small 4 0.60/1.20 EUR | Small 4 0.20/0.70 EUR | Kolibri instead of Mistral | n.a. |

IONOS lists Qwen3.8-27B at 0.45/2.70 USD, Qwen3.5-397B at 0.67/4.00
USD, Mistral Small 24B at 0.11/0.33 USD, gpt-oss-120b at 0.17/0.71
USD, and Llama 3.3 70B at 0.71/0.71 USD ([ionos-model-hub],
[ionos-price-list]).
STACKIT lists Llama 3.3 70B at 0.45/0.65 EUR among 0.02 to 1.50 EUR
per 1M input across its shared catalog ([stackit-ai-model-serving]).
OVHcloud lists DeepSeek-V4.1-Flash-1017 at 0.31/1.25 USD,
Qwen3.8-27B at 0.47/3.19 USD, Qwen3.6-35B at 0.20/1.33 USD,
Mistral-Small-3.2 at 0.10/0.31 USD, and gpt-oss-120b at 0.09/0.47 USD
([ovhcloud-catalog]); its catalog holds no GLM or Kimi models.
Kimi K2.6 and K3 are also on inference.eu with EU data centre
processing and no public per-model prices ([inference-eu-models]).
Aurora lists DeepSeek V4.1 Flash at 0.20/0.60 USD, DeepSeek V4 Pro at
1.00/2.00 USD, GLM 5.2 at 1.00/3.00 USD, and Kimi K3 at 2.85/14.25 USD
(rates published September 2026, [aurora-pricing]). LowRouter passes through
provider list prices in EUR plus a 6.5 percent plus 0.50 EUR top-up fee in the
EU; its EU-sovereign GLM-5.3 Flash routes run 0.44 to 0.50 EUR per 1M output
([lowrouter-site]). AKI.IO lists DeepSeek V4.1 Flash TL5 at 0.25/1.00 EUR,
GLM 5.3 TL5 at 1.00/3.50 EUR, GLM 5.3 Flash TL4 at 0.15/0.60 EUR (TL3 at
0.125/0.40 EUR), Qwen3.8-27B TL5 at 0.15/0.65 EUR, Mistral Small 4 TL5 at
0.20/0.60 EUR, and Kolibri 1 TL5 at 0.15/0.55 EUR, all exclusive of VAT
([aki-io-pricing]).

## Provider setup notes

Base URLs below are verified only where cited. Pair each with the
model ID from the provider catalog.

- **Munito EU.** OpenAI base `https://api.eu.munito.ai/inference/v1`,
  Anthropic base `https://api.eu.munito.ai/inference`
  ([munito-regions]). Same key and code across regions; the base URL
  picks the region. `"api": "openai-completions"` or
  `"api": "anthropic-messages"`. EU standard-tier prices confirmed on
  its pricing page ([munito-pricing]).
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
- **IONOS.** OpenAI-compatible ([ionos-model-hub]); model IDs from
  its docs catalog. DPA is part of the contract
  ([ionos-data-handling]).
- **OVHcloud.** Base endpoint
  `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1`
  ([ovhcloud-docs-catalog-api]), OpenAI-compatible
  ([ovhcloud-docs-capabilities]); model IDs from its catalog
  ([ovhcloud-catalog]).
- **STACKIT.** OpenAI compatibility is documented for its inference
  API ([stackit-ai-docs]); shared-model catalog and EU01 region on
  the product page ([stackit-ai-model-serving]).
- **T-Systems.** OpenAI-compatible with a coding-agent setup guide
  ([t-systems-docs]); open-model IDs from its catalog
  ([t-systems-models]). Partner models run under provider terms.
- **Scaleway, Nebius.** OpenAI-compatible; `models.json` with
  provider `baseUrl` and model IDs from each catalog
  ([scaleway-generative-apis], [nebius-token-factory]). Nebius public
  endpoints carry no region guarantee; sensitive use needs Dedicated
  EU plus account-level zero retention.
- **inference.eu.** OpenAI plus Anthropic formats, EU data centres,
  model IDs via `GET /v1/models` ([inference-eu-api]). Pricing via
  sales, billed in euros ([inference-eu-models]).
- **Melious.** OpenAI plus Anthropic formats, base
  `https://api.melious.ai/v1`, key shape `sk-mel-`
  ([melious-home]). Model IDs from its hub. Prices are net EUR for
  business customers ([melious-pricing]).
- **Powerspring.** Base `https://api.powerspring.eu/v1`,
  OpenAI-compatible; Claude Code works through its Anthropic Messages
  support ([powerspring-home]). Plain model IDs. Euro credits from
  10 EUR, no subscription.
- **Kontinent.** OpenAI-compatible gateway at
  `https://api.kontinent.ai/v1` with `sk-kt-` keys and
  provider-namespaced model IDs (e.g. `mistral/mistral-medium-3.5`);
  full list with euro per-1M prices and sovereignty tier via
  `GET /v1/models` ([kontinent-docs-quickstart],
  [kontinent-docs-models]). Cascade routing walks a caller-defined tier
  sequence from cheapest upward with same-level failover
  ([kontinent-gateway]). Billing is in euros end to end
  ([kontinent-pricing]). DPA under Art. 28 with TOM annex (AVV) is part
  of the contract documents ([kontinent-trust]).
- **TensorX.** OpenAI-compatible ([tensorx-home]); namespaced model
  IDs. Zero retention and DPA terms ([tensorx-trust]).
- **LLMBase.** Base `https://api.llmbase.ai/v1`, OpenAI Chat
  Completions, stable model IDs ([llmbase-docs-models]). German
  company with DPA included ([llmbase-services]).
- **AKI.IO.** OpenAI base `https://aki.io/openai/v1` (also
  `https://aki.io/v1`), Anthropic base `https://aki.io/anthropic/v1`,
  keys shaped `aki-...`, model IDs carry their Trust Level suffix
  (e.g. `deepseek-v4.1-flash-1017-tl5`); full list via
  `GET /openai/v1/models` ([aki-io-openai-compat]). Pin keys to TL4
  or TL5 for German or EU/EEA-only processing ([aki-io-dpa]). Euro
  prepaid credit, never expires, no subscription ([aki-io],
  [aki-io-berlin]).
- **EUrouter.** Base `https://www.eurouter.ai/api/v1`,
  OpenAI-compatible, one key for 175 models ([eurouter-ai],
  [eurouter-models]). Free, Plus, and Pro plans carry 15, 9, and
  3 percent markup over provider list prices ([eurouter-pricing]).
  DPA integral to the agreement ([eurouter-dpa]).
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

## OpenCode Go and Radius: no new EU rows

Both were checked for EU-relevant additions on
2026-12-08. Neither adds one.

- **OpenCode Go** serves 48 models from a single US endpoint
  (`https://opencode.ai/inference/go/openai/v1`) with no EU residency
  option stated ([opencode-go-models-dev]). The catalog now includes
  shortlist weights too (GLM-5.2, GLM-5.3, GLM-5.4,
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

Remaining gaps as of 2026-12-08: inference.eu publishes no seat and
no per-model prices (sales-led, euro billing); LLMBase publishes no
retention statement on its public pages and no per-coding-model price
list (entry from USD 0.18 per 1M input, prepaid from USD 5). Candidates
not yet ranked, found in a December 2026 comparison
([frontiere-eu-providers]) and not verified against their own docs
here: Berget AI (Sweden), Regolo.ai (Italy), Nextbit (Spain, EU
endpoint), Infomaniak (Switzerland), Eden AI and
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
