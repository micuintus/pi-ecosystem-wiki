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
  - nebius-legal-quick-guide
  - nebius-token-factory-terms
  - nebius-group-aoa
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

LLM APIs with an EU seat or EU hosting that Pi reaches through
`models.json`. Group A holds native EU providers: an EU operator
serving models from EU infrastructure. Group B holds routers and
gateways: one key across many upstream providers. Each group is ranked
on two axes, privacy (retention and training terms) and EU hosting
(seat, data center location, contractual terms). Every provider speaks
OpenAI-compatible Chat Completions unless noted.

## Contents

- [Pi setup pattern](#pi-setup-pattern)
- [Group A: native EU providers](#group-a-native-eu-providers)
  - [Privacy ranking (native)](#privacy-ranking-native)
  - [EU hosting ranking (native)](#eu-hosting-ranking-native)
- [Group B: routers and gateways](#group-b-routers-and-gateways)
  - [Privacy ranking (routers)](#privacy-ranking-routers)
  - [EU hosting ranking (routers)](#eu-hosting-ranking-routers)
- [Recommendation for Pi coding](#recommendation-for-pi-coding)
- [Prices per 1M tokens](#prices-per-1m-tokens)
- [Native provider details](#native-provider-details)
- [Router and gateway details](#router-and-gateway-details)
- [Not ranked here](#not-ranked-here)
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

The model then selects as `munito-eu/glm-5.3-flash` in `/model` or
`--model`. Anthropic-format endpoints use the same block with
`"api": "anthropic-messages"` ([pi-models-configuration]). Model IDs
come from the provider catalog, usually `GET /v1/models`. To route a
built-in provider through a proxy instead, set only its `baseUrl` and
keep its models and auth ([pi-models-docs]).

## Group A: native EU providers

### Privacy ranking (native)

Strongest documented retention and training terms first.

1. [AKI.IO](#akiio): zero retention, no training, and an Art. 28 GDPR
   DPA on Trust Levels 4 and 5, plus a Sec. 203 StGB addendum on
   Trust Level 5. Pin API keys to Trust Level 4 or 5.
2. [IONOS](#ionos-ai-model-hub): prompts and outputs never logged or
   stored, no subprocessors.
3. [Munito](#munito): zero retention by default, no training.
4. [TensorX](#tensorx): prompts held in memory for the request only,
   no training.
5. [Scaleway](#scaleway-generative-apis): zero retention except
   failed requests (HTTP 500), no training.
6. [Melious](#melious): no training, but zero retention covers only
   Melious-operated servers and Annex 4 providers.
7. [Mistral](#mistral-la-plateforme): zero retention only on
   application, otherwise default retention.
8. [OVHcloud](#ovhcloud), [STACKIT](#stackit),
   [T-Systems](#t-systems): no training, weaker retention wording than
   ranks 1 to 7.
9. [Powerspring](#powerspring), [LLMBase](#llmbase): Powerspring's
   zero retention holds on most requests rather than all. LLMBase
   publishes no retention statement.
10. [Nebius](#nebius-token-factory): zero retention is one switch in
    the account settings, but off by default; without it inputs and
    outputs are stored for speculative decoding.

### EU hosting ranking (native)

Strongest verifiable seat, data center location, and contractual
terms first.

1. [AKI.IO](#akiio), Berlin: AKI.IO GmbH (HRB 281336 B), Trust Level 5
   served from German data centers. Pin API keys to Trust Level 4 or 5.
2. [IONOS](#ionos-ai-model-hub), Montabaur: own German data centers.
3. [STACKIT](#stackit), Bad Friedrichshall: data hosted exclusively in
   Europe.
4. [TensorX](#tensorx), Ireland: own GPUs in Dublin and Helsinki.
5. [Scaleway](#scaleway-generative-apis), Paris: serves from Paris.
6. [OVHcloud](#ovhcloud), Roubaix: hosting in the EU.
7. [Melious](#melious), Saarbruecken: EU data centers with EU-only
   failover.
8. [LLMBase](#llmbase), Montabaur: German ISO 27001 data centers.
9. [Mistral](#mistral-la-plateforme), Paris: default storage in the
   EEA, EU regional endpoints optional.
10. [Munito](#munito), Paris: only the EU host keeps traffic in the EU.
11. [T-Systems](#t-systems), Germany: partner models run on the
    model makers' own infrastructure.
12. [Powerspring](#powerspring), Barcelona: API in Germany, inference
    on EU servers with no city or country named.
13. [Nebius](#nebius-token-factory), Amsterdam: public endpoints run
    in a "Global" region that can change without notice; only Dedicated
    endpoints are bound to the region chosen.

## Group B: routers and gateways

Downstream retention follows the selected upstream provider unless the
router hosts the weights itself.

### Privacy ranking (routers)

1. [Kontinent](#kontinent): the gateway stores no prompts or responses
   and publishes per-model zero-retention and no-training flags.
2. [Aurora](#aurora): prompts and outputs never stored, logged, or used
   for training.
3. [EUrouter](#eurouter): zero retention by default, no training, DPA
   with a public sub-processor list.
4. [LowRouter](#lowrouter): no prompt storage, metadata kept 90 days,
   DPA still a draft.
5. [inference.eu](#inferenceeu): promises EU-only processing and no
   training. It publishes no operator, seat, or imprint, and the
   promises cannot be checked.

### EU hosting ranking (routers)

1. [Kontinent](#kontinent), Berlin: Synaptix GmbH (HRB 263941 B),
   platform in Frankfurt, EU regions only.
2. [EUrouter](#eurouter), Amsterdam: all processing in the EU/EEA.
3. [Aurora](#aurora), Cracow: EU-only infrastructure, no non-EU parent
   company.
4. [LowRouter](#lowrouter), France: EU-sovereign routes ranked first by
   default.
5. [inference.eu](#inferenceeu), seat unpublished: claims EU data
   centers with EU-only failover.

## Recommendation for Pi coding

Rows follow the privacy rankings, group A first.

| Need | Group | Pick | Why |
|---|---|---|---|
| German-hosted open weights, euro prepaid, no subscription | A | AKI.IO ([aki-io]) | Berlin seat, zero retention and no training on Trust Levels 4 and 5, Trust Level 5 in German data centers, OpenAI plus Anthropic formats; pin keys to Trust Level 4 or 5 |
| Maximum sovereignty, narrow open-model choice | A | IONOS, STACKIT ([ionos-data-handling], [stackit-ai-model-serving]) | German seat and data centers, no training; no Kimi, Muse, or Gemini models |
| Zero retention by default, cheap Anthropic-format models | A | Munito ([munito-regions]) | EU host, `store` defaults to false, OpenAI plus Anthropic formats |
| Price to performance, France | A | Scaleway, OVHcloud, Mistral EU endpoint | Paris or EU hosting; zero retention (Scaleway) or zero retention on application (Mistral) |
| German contract, open models, subscription | A | Melious ([melious-pricing]) | Saarbruecken seat, OpenAI plus Anthropic formats, monthly plans or pay as you go |
| German contract with frontier partners | A | T-Systems ([t-systems-docs]) | Open models on T Cloud Germany; OpenAI, Anthropic, and Google models on the model makers' infrastructure |
| Wide catalog behind one EU key, Berlin contract | B | Kontinent ([kontinent-gateway]) | 170 plus models from 14 providers, cascade routing, no prompt storage at the gateway, per-model zero retention and training flags |
| Never-store route with a Pi guide | B | Aurora ([aurora-pi-guide]) | Polish operator, French and Polish regions, OpenAI format only |
| EU-only router with a DPA | B | EUrouter ([eurouter-dpa]) | Amsterdam operator, 175 models, zero retention by default, no training |
| EU-sovereign default routing with a Pi package | B | LowRouter ([lowrouter-site]) | French router, EU-sovereign routes ranked first, Pi provider package |
| Claude and Gemini behind one EU key | B | inference.eu ([inference-eu-models]) | Only provider here listing Claude Sonnet 5.5, Opus 5, Haiku 5.5, Gemini 3.8 Flash, and Gemini 4 Argon with EU-only failover; no operator published, do not sign on its promises alone |

Before signing, request the DPA, subprocessor list, and data center
list, and test the endpoint in Pi.

## Prices per 1M tokens

Input/output in the billed currency, as listed on 2026-12-08. VAT
handling differs per provider. `n.a.` means the model is not in the
provider's published catalog. Column sources: Scaleway
([scaleway-pricing]), Mistral ([mistral-pricing], Codestral
[mistral-codestral-model]), T-Systems ([t-systems-models]), Melious
([melious-pricing]), Munito EU ([munito-pricing]), Powerspring
([powerspring-home]).

| Model | Scaleway | Mistral | T-Systems | Melious | Munito EU | Powerspring |
|---|---|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | 0.60/1.80 EUR | 0.30/1.20 USD | 0.30/1.20 EUR | 0.30/1.20 EUR | 0.30/1.20 USD | 0.19/0.57 EUR |
| GLM 5.3 / 5.4 / Flash | 5.3 at 0.60/5.50 EUR | 5.4 and 5.3 at 1.40/4.40, Flash 0.15/0.50 USD | 5.4 at 1.40/4.40 EUR | 5.3 at 1/3, Flash 0.10/0.40 EUR | Flash 0.15/0.50 USD | Flash 0.09/0.33 EUR |
| Qwen3.8-27B | 0.60/3.30 EUR | n.a. | 0.50/2.50 EUR | 0.40/2.40 EUR | 0.20/2.70 USD | 0.09/0.38 EUR |
| Kimi K2.6 / K3 | n.a. | n.a. | n.a. | K2.6 1/4.45 EUR | n.a. | n.a. |
| Mistral Small / Codestral | Small 0.15/0.35 EUR | Small 4 0.15/0.60, Codestral 0.30/0.90 USD | Small 4 0.60/1.20 EUR | Small 4 0.20/0.70 EUR | Kolibri instead of Mistral | n.a. |

Per-model prices outside the table. AKI.IO lists DeepSeek V4.1 Flash
TL5 at 0.25/1.00 EUR, GLM 5.3 TL5 at 1.00/3.50 EUR, GLM 5.3 Flash TL4
at 0.15/0.60 EUR (TL3 at 0.125/0.40 EUR), Qwen3.8-27B TL5 at
0.15/0.65 EUR, Mistral Small 4 TL5 at 0.20/0.60 EUR, and Kolibri 1 TL5
at 0.15/0.55 EUR, all exclusive of VAT ([aki-io-pricing]). IONOS lists
Qwen3.8-27B at 0.45/2.70 USD, Qwen3.5-397B at 0.67/4.00 USD, Mistral
Small 24B at 0.11/0.33 USD, gpt-oss-120b at 0.17/0.71 USD, and Llama
3.3 70B at 0.71/0.71 USD ([ionos-model-hub], [ionos-price-list]).
STACKIT lists Llama 3.3 70B at 0.45/0.65 EUR, within 0.02 to 1.50 EUR
per 1M input across its shared catalog ([stackit-ai-model-serving]).
OVHcloud lists DeepSeek-V4.1-Flash-1017 at 0.31/1.25 USD, Qwen3.8-27B
at 0.47/3.19 USD, Qwen3.6-35B at 0.20/1.33 USD, Mistral-Small-3.2 at
0.10/0.31 USD, and gpt-oss-120b at 0.09/0.47 USD ([ovhcloud-catalog]).
Aurora lists DeepSeek V4.1 Flash at 0.20/0.60 USD, DeepSeek V4 Pro at
1.00/2.00 USD, GLM 5.2 at 1.00/3.00 USD, and Kimi K3 at 2.85/14.25 USD
(rates published September 2026, [aurora-pricing]). LowRouter's
EU-sovereign GLM-5.3 Flash routes run 0.44 to 0.50 EUR per 1M output
([lowrouter-site]).

Plans and fees. Melious sells a 49 EUR/month Basic plan, a 149
EUR/month Pro plan, or pay as you go, net EUR for business customers
([melious-pricing]). T-Systems plans start at a 1,000 EUR/month
minimum ([t-systems-docs]). AKI.IO sells euro prepaid credit that never
expires, with no subscription ([aki-io], [aki-io-berlin]). Powerspring
sells euro credits from 10 EUR, no subscription ([powerspring-home]).
Kontinent bills in euros per 1M tokens
end to end ([kontinent-pricing]). EUrouter's Free, Plus, and Pro plans
add 15, 9, and 3 percent over provider list prices ([eurouter-pricing]).
LowRouter passes provider list prices through in EUR plus a 6.5
percent plus 0.50 EUR top-up fee in the EU ([lowrouter-site]).
inference.eu prices through sales and bills in euros on a European
contract, with no public per-model prices ([inference-eu-models],
[inference-eu-home]).

## Native provider details

Order follows the privacy ranking. Base URLs are given where the
provider documents them.

### AKI.IO

- Operator: AKI.IO GmbH, Berlin (Charlottenburg HRB 281336 B)
  ([aki-io-imprint]).
- Data centers: AKI.IO sorts routes into Trust Levels TL0 to TL5. TL5
  runs on AKI.IO-operated infrastructure in German data centers
  (ISO 27001), TL4 and TL3 in the EU/EEA. TL0 to TL2 permit global
  processing under provider terms ([aki-io], [aki-io-models]).
- Privacy: TL5 has a German operator, TL4 an EU/EEA controller. Both
  carry zero data retention, no training on customer data, and a DPA
  under Art. 28 GDPR with a sub-processor annex ([aki-io-dpa]). A key
  enforces a minimum Trust Level: requests below it are blocked, with
  no silent fallback to another model or provider ([aki-io],
  [aki-io-berlin]). TL5 supports Sec. 203 StGB workflows through a
  separate confidentiality addendum. Pin keys to TL4 or TL5.
- Models: open weights, each model ID carrying its Trust Level suffix
  (`deepseek-v4.1-flash-1017-tl5`).
- Pi setup: OpenAI base `https://aki.io/openai/v1` (also
  `https://aki.io/v1`), Anthropic base `https://aki.io/anthropic/v1`,
  keys shaped `aki-...`, full list via `GET /openai/v1/models`
  ([aki-io-openai-compat]).

### IONOS AI Model Hub

- Operator: IONOS Cloud GmbH, Montabaur ([ionos-impressum]).
- Data centers: own German data centers ([ionos-data-handling]).
- Privacy: prompts and outputs are never logged, never written to
  persistent storage, never used for training, and never disclosed to
  model makers. No subprocessors, access restricted to EU-based staff,
  ISO 27001 plus BSI C5 scope. The DPA is part of the contract and
  needs no separate signature ([ionos-data-handling]).
- Models: open weights; no Kimi, Muse, or Gemini ([ionos-model-hub]).
- Pi setup: OpenAI-compatible, model IDs from its docs catalog
  ([ionos-model-hub]).

### Munito

- Operator: Paris ([munito-regions]).
- Data centers: EU and US regions are separate hosts. Only the EU host
  keeps traffic in the EU ([munito-regions]).
- Privacy: zero data retention by default. Prompts and outputs are
  processed only to answer the request, then removed. No training, no
  sale. The DPA under Art. 28 GDPR is part of the Terms of Service, no
  signature needed ([munito-data-privacy], [munito-gdpr-residency]).
  `store` defaults to false ([munito-regions]).
- Models: open weights, Kolibri instead of Mistral models
  ([munito-pricing]).
- Pi setup: OpenAI base `https://api.eu.munito.ai/inference/v1`,
  Anthropic base `https://api.eu.munito.ai/inference`. The same key
  and code work across regions; the base URL picks the region
  ([munito-regions]).

### TensorX

- Operator: Irish company acting as GDPR processor ([tensorx-trust]).
- Data centers: own GPU infrastructure in Dublin and Helsinki
  ([tensorx-trust]).
- Privacy: prompts and completions stay in volatile memory for the
  lifetime of the request and are never stored, logged, or used for
  training. Only account, usage, billing, and security metadata is
  kept. The DPA is part of the terms, no signature needed
  ([tensorx-trust]).
- Models: namespaced model IDs ([tensorx-home]).
- Pi setup: OpenAI-compatible ([tensorx-home]).

### Scaleway Generative APIs

- Operator: Scaleway, Paris ([scaleway-generative-apis]).
- Data centers: Paris ([scaleway-generative-apis]).
- Privacy: zero retention, no training, no model-maker access to
  prompts. Failed requests (HTTP 500) are kept briefly for debugging
  ([scaleway-generative-apis]).
- Models: open weights and Mistral models; no Kimi
  ([scaleway-pricing]).
- Pi setup: OpenAI-compatible, `baseUrl` and model IDs from its
  catalog ([scaleway-generative-apis]).

### Melious

- Operator: Saarbruecken, per its DPA ([melious-dpa]).
- Data centers: Germany, the EU, or the EEA, with EU-only failover
  ([melious-home]).
- Privacy: never trains on customer data. The DPA's zero-retention
  clause covers only Melious-operated servers and specifically marked
  Annex 4 providers, not other subprocessors ([melious-dpa]).
- Models: open weights including Kimi K2.6, IDs from its model hub
  ([melious-pricing], [melious-home]).
- Pi setup: OpenAI plus Anthropic formats, base
  `https://api.melious.ai/v1`, keys shaped `sk-mel-` ([melious-home]).

### Mistral La Plateforme

- Operator: French company, Paris ([mistral-ai]).
- Data centers: default storage in the EEA. Regional inference is an
  optional service with dedicated EU endpoints on the same API surface
  ([mistral-regional-inference]). The US endpoint is opt-in.
- Privacy: zero retention on application only, for pay-as-you-go
  plans and the stateless API. Default retention otherwise. Training
  opt-out available ([mistral-ai]).
- Models: Mistral models including Codestral, plus DeepSeek and GLM
  ([mistral-pricing], [mistral-codestral-model]).
- Pi setup: Large 4 accepts `reasoning_effort` of `low`, `medium`, and
  `high`, rejects `none` with HTTP 400, and defaults to high when the
  parameter is omitted ([mistral-reasoning-docs]). The EU regional
  endpoint serves the same API ([mistral-regional-inference]).
  Rejections on third-party EU hosts are per-host restrictions, not
  Mistral behavior. In Pi, map thinking levels to those three strings
  via `thinkingLevelMap` on a `reasoning: true` model and never map a
  level to `none` ([pi-models-configuration]). Not tested end to end
  against the EU endpoint.

### OVHcloud

- Operator: French company, Roubaix ([ovhcloud-terms]).
- Data centers: EU ([ovhcloud-terms]).
- Privacy: no training on customer data ([ovhcloud-docs-capabilities]).
- Models: open weights; no GLM or Kimi ([ovhcloud-catalog]).
- Pi setup: base `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1`
  ([ovhcloud-docs-catalog-api]), OpenAI-compatible
  ([ovhcloud-docs-capabilities]), model IDs from its catalog
  ([ovhcloud-catalog]).

### STACKIT

- Operator: Schwarz Digits Cloud, Bad Friedrichshall
  ([stackit-imprint]).
- Data centers: shared-model region EU01, data hosted exclusively in
  Europe ([stackit-ai-model-serving]).
- Privacy: no training on customer data ([stackit-ai-model-serving]).
- Models: shared-model catalog; no Kimi, Muse, or Gemini
  ([stackit-ai-model-serving]).
- Pi setup: OpenAI compatibility documented for its inference API
  ([stackit-ai-docs]).

### T-Systems

- Operator: Germany ([t-systems-docs]).
- Data centers: open models on T Cloud in Germany. Partner models run
  on the model makers' own infrastructure under foreign terms
  ([t-systems-docs], [t-systems-models]).
- Privacy: no training on customer data, for the T Cloud models only
  ([t-systems-docs]).
- Models: open models plus OpenAI, Anthropic, and Google partner
  models ([t-systems-models]).
- Pi setup: OpenAI-compatible with a coding-agent setup guide
  ([t-systems-docs]), open-model IDs from its catalog
  ([t-systems-models]).

### Powerspring

- Operator: built by Poolside Ventures in Barcelona, Spanish invoicing
  and EU VAT handling ([powerspring-about], [powerspring-home]).
- Data centers: API in Germany, inference on EU servers owned by EU
  companies ([powerspring-home]).
- Privacy: no request or answer content stored, only billing and
  support metadata. Never trains. The DPA is part of its terms. Zero
  retention holds on most requests rather than all
  ([powerspring-data-protection]).
- Models: plain model IDs ([powerspring-home]).
- Pi setup: base `https://api.powerspring.eu/v1`, OpenAI-compatible.
  Claude Code works through its Anthropic Messages support
  ([powerspring-home]).

### LLMBase

- Operator: Eyloo GmbH, Montabaur ([llmbase-eyloo]).
- Data centers: Germany, ISO 27001 ([llmbase-services]).
- Privacy: no training, DPA included. No retention statement on its
  public pages ([llmbase-services]).
- Models: stable model IDs ([llmbase-docs-models]).
- Pi setup: base `https://api.llmbase.ai/v1`, OpenAI Chat Completions
  ([llmbase-docs-models]).

### Nebius Token Factory

- Operator: Nebius Group N.V., registered seat Amsterdam
  ([nebius-group-aoa]); Token Factory contracts run with Nebius B.V.
- Data centers: public endpoints show region "Global" and can move
  without notice. Dedicated endpoints stay in the region chosen, as a
  DPA commitment. Inputs and outputs kept for speculative decoding are
  stored in Finland ([nebius-legal-quick-guide]).
- Privacy: Zero Data Retention is an organization-level switch on the
  account profile page, off by default. With it on, inputs and outputs
  are not stored after the request. With it off, they are kept for
  speculative decoding ([nebius-legal-quick-guide]). The supplemental
  terms also allow training the small draft models used for
  speculative decoding on that data, until you opt out
  ([nebius-token-factory-terms]). Transfers outside the EU rely on SCCs
  and the EU-US Data Privacy Framework ([nebius-legal-quick-guide]).
- Models: open weights from its catalog ([nebius-token-factory]).
- Pi setup: OpenAI-compatible, `baseUrl` and model IDs from its
  catalog ([nebius-token-factory]).

## Router and gateway details

Order follows the privacy ranking.

### Kontinent

- Operator: Synaptix GmbH, Berlin (Charlottenburg HRB 263941 B)
  ([kontinent-imprint]).
- Data centers: platform in Frankfurt (eu-central-1), inference in EU
  data centers across 14 providers ([kontinent-gateway],
  [kontinent-about]). The catalog serves EU regions only, mixing
  EU-owned (`strict`) and hyperscaler EU-region (`pragmatic`) routes
  ([kontinent-docs-models]).
- Privacy: the gateway persists no prompts or responses, only billing
  metadata (timestamp, model, tokens, cost, latency). A DPA under
  Art. 28 GDPR with TOM annex (AVV) is part of the contract documents
  ([kontinent-trust]). Every model carries machine-readable `zdr`
  (`default`, `partial`, `none`) and `no_training` flags
  ([kontinent-docs-models]). The Trust Center rates each provider on
  contractual evidence only ([kontinent-ranking]).
- Models: 170 plus models across 14 providers on one key
  ([kontinent-gateway]).
- Pi setup: base `https://api.kontinent.ai/v1`, keys shaped `sk-kt-`,
  provider-namespaced model IDs (`mistral/mistral-medium-3.5`). The
  full list with euro per-1M prices and sovereignty tier comes from
  `GET /v1/models` ([kontinent-docs-quickstart],
  [kontinent-docs-models]). Cascade routing walks a caller-defined tier
  sequence from the cheapest upward, escalates on a check failure, and
  fails over within the same level ([kontinent-gateway]).

### Aurora

- Operator: Aurora Infrastructure EU sp. z o.o., Poland
  (KRS 0001166368), with no non-EU parent company ([aurora-legal]).
- Data centers: Albi and Champs-sur-Marne in France, Cracow in Poland,
  under French and Polish jurisdiction. Data stays in the selected
  region ([aurora-site], [aurora-legal]).
- Privacy: prompts and outputs are never stored, logged, or used for
  training ([aurora-site], [aurora-legal]).
- Models: DeepSeek, GLM, and Kimi models ([aurora-pricing]).
- Pi setup: base `https://ai.aur.lu/v1` (already ends in `/v1`),
  `"api": "openai-completions"`, `authHeader: true`, model IDs exactly
  as the catalog returns them including the author prefix
  (`deepseek/deepseek-v4-flash`). Aurora publishes its own Pi guide
  with this `models.json` shape ([aurora-pi-guide]). No Anthropic
  Messages and no OpenAI Responses support
  ([aurora-inference-docs]).

### EUrouter

- Operator: EUrouter B.V., Amsterdam (KvK 42054357)
  ([eurouter-terms]).
- Data centers: all processing exclusively in the EU/EEA
  ([eurouter-terms]).
- Privacy: zero retention of request and response content by default,
  only billing and operation metadata kept. Input data never trains
  models. The DPA is integral to the agreement, with a public
  sub-processor list and an objection right ([eurouter-privacy],
  [eurouter-dpa]).
- Models: 175 routed models ([eurouter-ai], [eurouter-models]).
- Pi setup: base `https://www.eurouter.ai/api/v1`, OpenAI-compatible,
  one key ([eurouter-ai]).

### LowRouter

- Operator: French router ([lowrouter-site]).
- Data centers: the default ranking puts EU-sovereign routes first
  ([lowrouter-site]).
- Privacy: prompts are not stored, only per-request metadata kept 90
  days. The DPA is still a draft; request it before signing
  ([lowrouter-site]).
- Models: provider-namespaced (`z-ai/glm-5.3-flash`) or `auto/`
  prefixed for ranked routing ([lowrouter-site]).
- Pi setup: base `https://api.lowrouter.ai/v1`,
  `"api": "openai-completions"`, one key. A Pi provider package
  exists: `pi install npm:@lowrouter/pi-provider`
  ([lowrouter-pi-package]).

### inference.eu

- Operator: no seat, imprint, or operator published anywhere on its
  site ([inference-eu-home]). Its contractual promises cannot be
  checked without an identifiable counterparty. Do not sign on them
  alone.
- Data centers: EU data centers with EU-only failover, as claimed
  ([inference-eu-home]).
- Privacy: claims EU-only processing including failover, no training,
  and one DPA. SOC 2 Type II is in observation and ISO 27001 in
  progress, per its homepage ([inference-eu-home]).
- Models: vendor models (Claude Sonnet 5.5, Opus 5, Haiku 5.5, Gemini
  3.8 Flash, Gemini 4 Argon) plus open weights (Kimi K2.6 and K3, GLM,
  Qwen, DeepSeek) behind one key ([inference-eu-models]).
- Pi setup: OpenAI plus Anthropic formats, model IDs via
  `GET /v1/models` ([inference-eu-api]).

## Not ranked here

- OpenCode Go serves 48 models from a single US endpoint
  (`https://opencode.ai/inference/go/openai/v1`) with no EU residency
  option stated ([opencode-go-models-dev]). The catalog includes
  GLM-5.2, GLM-5.3, GLM-5.4, Qwen3.8-flash and Qwen3.8-max, Qwen4-max,
  Kimi K3 and K3.1 Pro, DeepSeek V4.1-flash, MiniMax M3 and M4, Muse
  Spark, MiMo V2.5 and V2.6, LongCat, Hy4, Step 5, Claude Haiku 5.5, and
  Gemini 4 Argon. It is a price anchor for the same weights, not an EU
  route.
- Radius (Earendil's Pi gateway) routes inference through OpenRouter
  and publishes a per-model data policy with training and retention
  columns, zero retention explicit per model ([radius-model-catalog]).
  Radius keeps prompts only in a short-lived in-memory cache and never
  trains. Organization owners can restrict models to zero-retention
  ones on the Privacy page. The catalog page makes no EU residency
  claim. Radius filters for privacy; it is not an EU-hosting route.
- A December 2026 comparison ([frontiere-eu-providers]) lists further
  candidates, not verified against their own docs: Berget AI (Sweden),
  Regolo.ai (Italy), Nextbit (Spain, EU endpoint), Infomaniak
  (Switzerland), Eden AI and Cortecs (routers), GreenPT, evroc, and
  Infercom (compute owners behind router routes). It places Gcore and
  Koyeb outside pay-per-token scope (dedicated GPU only).

## See also

- [Provider Extensions](provider-extensions.md): Pi extensions for
  OpenCode Zen and Go, Nebius Token Factory, EUrouter ([eurouter-ai]),
  and the extension gap for other EU providers
- [How to Evaluate a Pi Extension](../references/evaluation.md): the
  live-signal recipes this page omits by design
- [EU LLM provider directory](https://inference.eu/ai-providers/):
  sovereignty comparison across 25 providers, published by inference.eu
  ([inference-eu-provider-directory])
