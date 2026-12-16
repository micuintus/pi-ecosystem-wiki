---
title: Pi ChatGPT Plan and Codex Subscription Extensions
type: ecosystem
updated: 2026-12-16
sources:
  - pi-subscriptions-docs
  - pi-subs-usage
  - howaboua-codex-conversion
  - howaboua-codex-provider
  - howaboua-pr-654
  - openai-codex-plan
  - openai-siwc-token-sharing
  - openai-siwc-sign-in
  - openai-siwc-preview
  - pi-read-tool-ts
  - pi-ai-types-ts
  - pi-openai-chatgpt-oauth-ts
  - pi-openai-codex-oauth-ts
  - pi-issue-3200
tags: [extension, chatgpt, openai, codex, subscription, oauth, audio]
entries:
  - id: pi-codex-conversion
    name: "@howaboua/pi-codex-conversion"
    repo: IgorWarzocha/howaboua-agent-stuff
    npm: "@howaboua/pi-codex-conversion"
    role: codex-toolset
    notes: "Codex-shaped shell, patch and image tools plus `read_audio`, execution modes (Code, VM Code, TS Notebook) and background shell sessions for Pi models."
  - id: pi-codex-provider
    name: "@howaboua/pi-codex-provider"
    repo: IgorWarzocha/howaboua-agent-stuff
    npm: "@howaboua/pi-codex-provider"
    role: codex-transport
    notes: "Faster cached Codex turns, native Codex V2 encrypted compaction, OpenAI request controls, usage tracking and Persistent mode on Pi's existing Codex login. Reconstructs ordered audio input for `read_audio` tool results."
  - id: pi-subs-usage
    name: pi-subs-usage
    repo: jvm/pi-mono
    npm: pi-subs-usage
    role: quota-footer
    notes: "Subscription usage and reset times in Pi's footer and `/subs-usage` panel, including Codex 5h and 7d windows, model-specific windows and banked resets."
---

# Pi ChatGPT Plan and Codex Subscription Extensions

Pi supports a ChatGPT plan in core through two OAuth logins; no
extension is required to use the plan. Extensions add Codex-shaped
tools, Codex transport and compaction, GPT-6.3 Astra audio, and a
subscription quota footer.

## Two sign-in paths

| Command | Provider | Models and limits |
|---|---|---|
| `/login openai`, then **Sign in with ChatGPT** | `openai` | OpenAI API models on the ChatGPT plan. Works with the Go, Plus, Pro and Business plans; Decision models are unavailable with this sign-in ([pi-subscriptions-docs]). |
| `/login openai-codex`, then **Sign in with an account** | `openai-codex` | Codex models through ChatGPT, the same service the Codex app uses, with the plan's Codex limits ([pi-subscriptions-docs]). |

OpenAI's Codex help page says Codex is included across ChatGPT plans,
including Free and Go, with usage limits varying by plan
([openai-codex-plan]).

### Terms note: two OAuth clients

`/login openai` follows OpenAI's Sign in with ChatGPT token-sharing
flow. Pi sends `client_id=dynamic_agent_client`, the `Pi` agent name
hint, a host ID, the `chatgpt.tokens.use.direct` scope and a
`127.0.0.1:1455` loopback callback, then sends the access token
directly to `api.openai.com` ([pi-openai-chatgpt-oauth-ts]). OpenAI
documents this flow for open-source and locally hosted apps: the user
authorizes the agent during OAuth, the app receives an issued client
ID bound to the account and workspace, and each host has its own host
ID ([openai-siwc-token-sharing], [openai-siwc-sign-in]). Its preview
limitations require `store: false` and `stream: true`, omit several
Responses fields and hosted tools, and do not support audio or video
input ([openai-siwc-preview]).

`/login openai-codex` signs in with OpenAI's Codex OAuth client, sets
`codex_cli_simplified_flow=true`, shares the Codex CLI's
`localhost:1455/auth/callback` port, and offers device-code sign-in at
`https://auth.openai.com/codex/device`
([pi-openai-codex-oauth-ts]). OpenAI's Codex help page addresses
ChatGPT-plan sign-in for OpenAI's Codex clients (desktop app, CLI,
IDE extension and web) and says the ChatGPT Terms of Use and Privacy
Policy apply to data shared between Codex and ChatGPT
([openai-codex-plan]). The Sign in with ChatGPT token-sharing docs do
not describe the Codex client login. Because the Sign in with ChatGPT
flow does not support audio input, GPT-6.3 Astra audio in Pi runs
through the Codex login ([openai-siwc-preview], [howaboua-codex-provider]).

## Codex packages

Two extensions from `IgorWarzocha/howaboua-agent-stuff` cover the Codex
side; either works alone.

- [`@howaboua/pi-codex-conversion`](https://pi.dev/packages/@howaboua/pi-codex-conversion)
  gives GPT models Codex-shaped shell, patch and image tools, plus
  execution modes (one-shot JavaScript `Code`, conversation-local
  `VM Code`, persistent `TS Notebook`), background and interactive
  shell sessions, and `read_audio`
  ([howaboua-codex-conversion]).
- [`@howaboua/pi-codex-provider`](https://pi.dev/packages/@howaboua/pi-codex-provider)
  adds faster cached Codex turns, native Codex V2 encrypted
  compaction, OpenAI controls (Fast Mode, Daybreak, Verbosity,
  Responses Lite), local usage and quota tracking, and Persistent
  mode. Its settings live under `/codex-provider`, and it uses Pi's
  existing Codex login ([howaboua-codex-provider]).

Audio requires both: Conversion supplies `read_audio` and preserves
clip positions in tool results because Pi's native content types do
not carry audio; Provider reconstructs the ordered input for Codex
turns and native compaction ([howaboua-pr-654]).

## GPT-6.3 Astra audio

With both packages installed, select GPT-6.3 Astra and ask it to listen
to a local file. `read_audio` accepts WAV, MP3, M4A, WebM and Ogg;
clips must stay under 46.5 MiB, or under 24 MiB when VM Code runs on
Bun; split recordings longer than 20 minutes first
([howaboua-codex-conversion]).

When audio exceeds the combined limit, Pi trims clips Astra has
already heard. Ordinary turns favour recent clips; OpenAI V2
compaction drops the already-heard clips first to keep more of the
prompt eligible for cache reuse. Unsampled clips stay protected, and a
clip dropped from context can be read again by path
([howaboua-codex-provider], [howaboua-pr-654]).

`/persistent` toggles Persistent mode on GPT-6.3 Astra through Codex,
and `/persistent on`, `/persistent off` or `/persistent <task>` set it
explicitly. The mode adds a rolling 24-hour working budget and an
interruptible local sleep tool, can use more quota, and needs Pi to
keep running; a final answer ends the turn. The selection follows the
session branch through compaction and resume, other models pause it,
and new sessions and forks start with it off
([howaboua-codex-provider], [howaboua-pr-654]).

## Codex V2 compaction

`/codex-provider context` sets the compaction method
([howaboua-codex-provider]):

| Method | What survives compaction |
|---|---|
| **Pi summary** | A readable summary. Default. |
| **Codex V2** | An encrypted OpenAI checkpoint and recent user messages. |
| **Both** | The checkpoint plus a readable summary, at extra summarisation cost. |

**Kept user messages** sets the verbatim budget for recent user
messages kept alongside an encrypted checkpoint: 8k, 16k, 32k or 64k
tokens, default 64k. It is not the total context limit. Codex V2 and
Both need a Codex model or a custom model with **Codex features (this
model)** enabled. Choose **Both** before creating a checkpoint you need
on another provider or without the provider extension, or convert an
encrypted-only checkpoint to a Pi summary before switching; other
routes use Pi summary without erasing the saved method
([howaboua-codex-provider]).

## Quota footer with pi-subs-usage

[`pi-subs-usage`](https://pi.dev/packages/pi-subs-usage) adds
subscription usage and reset times to Pi's footer and a `/subs-usage`
panel. It uses Pi-managed credentials and refreshes readings in the
background. Bars show consumed allowance, not estimates from the
current session ([pi-subs-usage]).

For Codex (`openai-codex`) it shows the account's duration windows,
normally 5h and 7d, plus matching model-specific windows and banked
resets when supplied, using Pi's resolved ChatGPT OAuth bearer and
account ID. For `openai` it does not read quota with the Sign in with
ChatGPT token; if an `openai-codex` login exists, selecting `openai`
shows that Codex account's cached usage, which may belong to a
different account. Without a Codex login, a native OAuth login shows
`[native quota unavailable]` and API-key auth shows `[subscription
auth required]`. A failed Codex refresh clears the numbers instead of
reusing a stale token ([pi-subs-usage]).

## Native audio gap

Pi core's `read` tool covers text files and images (jpg, png, gif,
webp, bmp) and returns `{ type: "image", data, mimeType }` blocks
([pi-read-tool-ts]). `UserMessage.content` and
`ToolResultMessage.content` accept `TextContent | ImageContent`; there
is no audio or video content block ([pi-ai-types-ts]).

Issue #3200 asks to extend the `prompt` RPC command to forward video
and audio content alongside images. It is open, and badlogic replied
on 2026-04-20: "this will take a while i'm afraid."
([pi-issue-3200]). Audio in Pi therefore depends on an extension
transport: Conversion's `read_audio` tool result plus Provider's
reconstruction of the ordered input ([howaboua-pr-654]).

## Picking guide

| What you want | Pick |
|---|---|
| ChatGPT plan in Pi with no extra packages | `/login openai` for OpenAI API models, or `/login openai-codex` for Codex models |
| Codex-shaped tools and prompts | `@howaboua/pi-codex-conversion` alone |
| Codex transport, Codex V2 compaction, Persistent mode | `@howaboua/pi-codex-provider` on `/login openai-codex` |
| GPT-6.3 Astra audio | `/login openai-codex` plus both howaboua packages |
| Subscription quota bars in the footer | `pi-subs-usage`; an `openai-codex` login also feeds the `openai` row |

## See also

- [Claude Pro/Max Subscription Extensions](claude-subscription-extensions.md): the Claude counterpart, covering subscription OAuth shapes and billing
- [Compaction Extensions](compaction-extensions.md): other compaction strategies across Pi extensions
- [Voice and Speech Extensions](voice-extensions.md): dictation, transcription and voice options
- [Provider Extensions](provider-extensions.md): non-built-in provider routes
