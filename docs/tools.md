# Tools reference

This page documents every tool of the three Tokenomat MCP servers. It follows the live `tools/list` schemas of the
production servers. The schemas are public: any client can read them without a key (see
[Reading the schemas yourself](#reading-the-schemas-yourself)).

| Server | Endpoint | Tools |
|---|---|---|
| Account (`ai.tokenomat/account`) | `https://tokenomat.ai/api/mcp` | [`get_account`](#get_account), [`list_models`](#list_models-account), [`get_usage`](#get_usage), [`explain_bill`](#explain_bill), [`simulate_route`](#simulate_route), [`recommend_model`](#recommend_model), [`top_up`](#top_up) |
| Media (`ai.tokenomat/media`) | `https://tokenomat.ai/api/mcp/media` | [`list_models`](#list_models-media), [`generate_image`](#generate_image), [`edit_image`](#edit_image), [`generate_video`](#generate_video), [`edit_video`](#edit_video), [`generate_speech`](#generate_speech), [`get_result`](#get_result), [`list_generations`](#list_generations) |
| Second opinion (`ai.tokenomat/second-opinion`) | `https://tokenomat.ai/api/mcp/second-opinion` | [`advise`](#advise), [`ask_model`](#ask_model), [`consensus`](#consensus), [`review_diff`](#review_diff) |

Prices are never hard-coded in this documentation. Call the free `list_models` tool of the account server (LLMs) or
of the media server (images, video, speech) for the current numbers.

## Common concepts

- **Tool errors.** A failed tool call returns a normal JSON-RPC result with `isError: true` and a JSON body:
  `error_code`, `message`, `next_step`. Codes are listed in [troubleshooting.md](./troubleshooting.md).
- **Annotations.** Every tool carries MCP annotations. Free tools are `readOnlyHint: true`; paid tools are
  `readOnlyHint: false`, `openWorldHint: true` and their titles end in "(paid)".
- **`idempotency_key`** (media tools). An optional unique string of up to 64 characters. A retry with the same key
  never charges twice; it returns the original job.
- **`job_id`** (media). Returned by `generate_image`, `edit_image`, `generate_video` and `edit_video`. Pass it to
  `get_result`, or use it as `source_generation_id`, `first_frame`, `reference_images`, `reference_videos` or
  `reference_audios` in a later call.
- **`confirm_cost`** (media). `generate_video`, `edit_video` and `generate_image` with `number_of_images > 1` return a
  USD quote on the first call and charge nothing. Repeat the same call with `confirm_cost` set to the quoted amount to
  start. If the price would be higher than the amount you confirmed, the call is refused with `PRICE_CHANGED` and
  nothing is charged; ask for a fresh quote.
- **`max_usd`** (second opinion). The maximum price of one call in USD across all internal model calls (default
  $0.50, at most $10). The call stops with an error instead of exceeding it.
- **Media files.** Media URLs are valid for 24 hours; call `get_result` again for fresh links. Generated files are
  kept for 30 days after creation.

---

## Account server

Endpoint `https://tokenomat.ai/api/mcp`. All tools are read-only and free. They describe the account and the key (or
OAuth connection) that makes the call. Nothing on this server can issue keys, raise budgets or change settings.

### `get_account`

**Free.** The Tokenomat account: email, balance in USD (paid, promo/bonus, reserved by in-flight requests, available)
and this API key's name, lifetime budget, daily cap and how much of them is spent.

**Parameters:** none.

```json
{ "name": "get_account", "arguments": {} }
```

<a id="list_models-account"></a>

### `list_models` (account)

**Free.** Models available through the Tokenomat gateway, with prices in USD per 1M tokens (input, output, cache
read, cache write 5m / 1h) and supported protocols (`anthropic`, `openai-chat`, `openai-responses`).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `vendor` | string | no | Optional vendor filter, e.g. `anthropic`, `openai`, `google`. |

```json
{ "name": "list_models", "arguments": { "vendor": "anthropic" } }
```

### `get_usage`

**Free.** Usage of this API key through the gateway: totals for the period (requests, tokens, USD charged) grouped by
model, plus the most recent requests. Each recent request carries a `request_id` for `explain_bill`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `period` | `"day"` \| `"week"` \| `"month"` | no | Totals window: last 24 hours, 7 days or 30 days. Default `day`. |
| `limit` | integer 1–50 | no | How many recent requests to return. Default 10. |

### `explain_bill`

**Free.** Explains a request charged to this API key: token categories at catalog prices, cache savings and
orchestration steps. Historical charges remain authoritative: the breakdown explains a charge, it does not change it.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `request_id` | string, 1–200 chars | yes | A request ID from `get_usage`. Only requests of the calling key are found. |

### `simulate_route`

**Free.** Estimates a model request at catalog prices without making a model call, and checks the available balance,
this key's and its project's lifetime and UTC daily budgets, and the key's allowed models. Input tokens exclude cache
reads. The result is a snapshot, not a reservation or an availability guarantee.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `model` | string, 1–200 chars | yes | Model id from `list_models`. |
| `input_tokens` | integer ≥ 0 | yes | Uncached input tokens. |
| `output_tokens` | integer ≥ 0 | yes | Output tokens. |
| `cache_read_tokens` | integer ≥ 0 | no | Input tokens read from cache. |

```json
{ "name": "simulate_route", "arguments": { "model": "claude-sonnet-5-6", "input_tokens": 20000, "output_tokens": 2000, "cache_read_tokens": 80000 } }
```

### `recommend_model`

**Free.** Suggests a cheaper model for the kinds of tasks this account runs (client protocol, context size, agent or
chat), based on aggregated task statistics: tasks finished without a failure as often, at a lower median task price.
The response names the sample size (closed tasks of each model) and the snapshot date. The window is fixed at 30 days
(`window_days` in the response). It is an estimate from averages, not a guarantee.

The tool is available only when model advice is enabled for the service. While it is off, the call returns
`NOT_FOUND` with the message "Model advice is turned off."

**Parameters:** none.

### `top_up`

**Free.** Returns a link to top up the Tokenomat balance in the web account (PayPal account or card, or crypto),
together with the current available balance. Nothing is charged or changed on the server; open the link in a browser
and sign in if needed.

**Parameters:** none.

---

## Media server

Endpoint `https://tokenomat.ai/api/mcp/media`. Generations are paid from the Tokenomat balance; `list_models`,
`get_result` and `list_generations` are free. A key needs the `gateway` and `mcp` scopes; an OAuth token must be
issued for this server.

How a paid generation is billed: the quoted price is held when the job starts and charged when it completes. A failed
or refused generation is not charged and the hold is released.

<a id="list_models-media"></a>

### `list_models` (media)

**Free.** Image, video and speech generation models with current per-unit USD prices, supported resolutions,
durations and constraints (for example `max_prompt_chars`, aspect ratios, reference-image limits). Call it before
quoting costs or choosing a model.

**Parameters:** none.

### `generate_image`

**Paid.** Starts an image generation and returns a `job_id`; poll `get_result` for the image URLs (typically 10–60
seconds). `number_of_images > 1` is a batch: the first call returns a quote and charges nothing; repeat it with
`confirm_cost`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string, up to 32 000 chars | yes | What to generate. English works best. `list_models` reports `max_prompt_chars` per model. |
| `model` | enum | no | `nano-banana-2-lite` (default), `nano-banana-2`, `nano-banana-2-1`, `nano-banana-pro`, `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst`, `qwen-image-3.0-pro`. See the model notes below. |
| `aspect_ratio` | enum | no | `1:1` (default), `3:2`, `2:3`, `4:3`, `3:4`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`, `9:21`. |
| `resolution` | `"512"` \| `"1024"` \| `"2048"` \| `"4096"` | no | Default `1024`. Allowed values differ by model. |
| `number_of_images` | integer 1–4 | no | Variants per call. Default 1. More than 1 requires `confirm_cost`. |
| `negative_prompt` | string, up to 1 000 chars | no | What to avoid. |
| `output_format` | `"jpeg"` \| `"png"` \| `"webp"` | no | Default `jpeg`. |
| `seed` | integer | no | For reproducible results. Rejected by `nano-banana-2-1`; ignored by GPT Image models. |
| `reference_images` | array of strings, up to 14 | no | The actual subject, product or style: a `job_id` of a completed image generation on this account, a public http(s) image URL, or an inline `data:image/png\|jpeg\|webp;base64,…` URL (max 10 MB each). Per-model limits are in `list_models`. A local file path cannot be read by this remote server. |
| `relaxed_filter` | boolean | no | Default `true` for Google image models: configurable safety thresholds off and adult person generation allowed. Pass `false` for the standard filter. Ignored by other image models. Non-configurable checks still apply, including the check of the finished image. |
| `confirm_cost` | number | for batches | The quoted total USD cost you accept. |
| `idempotency_key` | string, up to 64 chars | no | Retries with the same key never charge twice. |

Model notes:

- `nano-banana-2-lite`: the default and the lowest-priced Google option; 1024 only.
- `nano-banana-2`: 512, 2048 or 4096 output.
- `nano-banana-2-1`: 1024, 2048 or 4096 (no 512); adds the panoramic `1:4`, `4:1`, `1:8`, `8:1` and `9:21` ratios;
  no `seed`.
- `nano-banana-pro`: top Google quality, up to 4K.
- `gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`: OpenAI GPT Image 2.6, strongest at readable in-image text and
  long literal briefs; 1024, 2048 or 4096 (4K = 3840 on the long side) at the exact `aspect_ratio`, also with
  reference images. Flare is the fast tier, Sunburst the precision/editing tier. They ignore `seed` and
  `relaxed_filter`.
- `qwen-image-3.0-pro`: crisp small text and dense layouts; 1024 or 2048, up to 3 reference images, `seed` and
  `negative_prompt`.
- Panoramic `1:4`, `4:1`, `1:8`, `8:1` work on the four Nano Banana models; `9:21` only on `nano-banana-2-1`. GPT
  Image and Qwen take the standard ten ratios.

```json
{ "name": "generate_image", "arguments": { "prompt": "studio photo of a ceramic mug on linen, soft daylight", "model": "nano-banana-2-lite", "aspect_ratio": "4:5" } }
```

### `edit_image`

**Paid**, like a single image of the chosen model and resolution. Edits a previously generated image with a text
instruction on Nano Banana models (multi-turn editing: change colors, remove objects, restyle). To edit with GPT
Image or Qwen, pass the image to `generate_image` as `reference_images` instead. Returns a `job_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `source_generation_id` | string | yes | `job_id` of a completed image generation owned by this account. |
| `prompt` | string, up to 32 000 chars | yes | The edit instruction. |
| `model` | enum | no | `nano-banana-2` (default), `nano-banana-2-lite`, `nano-banana-2-1`, `nano-banana-pro`. |
| `aspect_ratio` | enum | no | Same values as `generate_image`; default `1:1`. Panoramic ratios on Nano Banana models, `9:21` only on `nano-banana-2-1`. |
| `resolution` | `"512"` \| `"1024"` \| `"2048"` \| `"4096"` | no | Default `1024`. |
| `output_format` | `"jpeg"` \| `"png"` \| `"webp"` | no | Default `jpeg`. |
| `seed` | integer | no | Not accepted by `nano-banana-2-1`. |
| `relaxed_filter` | boolean | no | Default `true`; see `generate_image`. |
| `idempotency_key` | string, up to 64 chars | no | Retries with the same key never charge twice. |

### `generate_video`

**Paid; cost confirmation is mandatory.** The first call returns a USD quote and charges nothing; repeat it with
`confirm_cost` set to the quoted amount to start. Returns a `job_id`; poll `get_result` (1–10+ minutes). Video is
priced per clip or per second of output, depending on the model (see `list_models`).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string, up to 32 000 chars | yes | What to film. `list_models` reports `max_prompt_chars` per model. |
| `model` | enum | no | `veo-3.1-fast` (default), `veo-3.1`, `omni-flash`, `omni-flash-1.0`, `wan-3.0`, `grok-imagine-video-1.5`. |
| `duration` | integer seconds | no | Default 8. Schema values: 4–15, 20, 30. Allowed values differ by model: see `durations_seconds` in `list_models`. |
| `resolution` | `"480p"` \| `"720p"` \| `"1080p"` \| `"4k"` | no | Default `720p`. Allowed values differ by model: see `resolutions` in `list_models`. |
| `aspect_ratio` | `"16:9"` \| `"9:16"` \| `"1:1"` \| `"3:2"` \| `"2:3"` | no | Default `16:9`. Veo, Omni Flash and Wan 3.0 take `16:9` or `9:16`; Grok Imagine Video 1.5 takes all five. |
| `with_audio` | boolean | no | Default `false`. Native audio for Veo models (costs more). Omni Flash and Grok Imagine Video always have audio. On `wan-3.0` audio is on by default and free; pass `false` for a silent clip. |
| `audio_prompt` | string, up to 500 chars | no | The desired sound, used when audio is on. |
| `negative_prompt` | string, up to 1 000 chars | no | What to avoid. On Omni Flash it is appended to the prompt as plain text. |
| `seed` | integer | no | Veo and `wan-3.0` only. |
| `number_of_videos` | integer, 1 | no | One clip per job. |
| `first_frame` | string | no | Start the clip from a still image: a completed image `job_id` on this account, a public image URL (including a signed URL from `get_result`, which is how you pick one variant of a batch), or an inline `data:image/…;base64,…` URL (max 10 MB). |
| `last_frame` | string | no | Closing frame for models that advertise it; requires `first_frame`. Same accepted forms. |
| `reference_images` | array of strings, up to 10 | no | Images that keep a subject, character or style consistent (not literal frames). Per-model limits and whether they combine with `first_frame`: see `input_images_note` in `list_models`. |
| `reference_videos` | array of strings, up to 5 | no | `wan-3.0` only: clips the model reads before generating, to rework a clip, continue its story or carry its characters into a new scene. Each item is a completed video `job_id`, a public video URL or a `reference_video_refs` value from the quote. Up to 15 s in total; **input seconds are billed like output seconds**, and input + output must fit in 30 s. Cannot be combined with `first_frame` / `last_frame`. The prompt refers to them as "Video 1", "Video 2" (job_ids first, then URLs). |
| `reference_audios` | array of strings, up to 5 | no | `wan-3.0` only: voice samples. The model takes the speaker's timbre from the sample and lip-syncs the character's lines to it, so one voice carries across a series of clips. Each item is a completed `generate_speech` job_id, a completed video job_id (its soundtrack is used), a public wav/mp3/m4a or video URL, a `data:audio/…;base64,…` value or a `reference_audio_refs` value from the quote. Up to 15 s of audio in total. **Input audio is not billed.** Cannot be combined with `first_frame` / `last_frame`. In the prompt the samples are "Audio 1", "Audio 2". |
| `relaxed_filter` | boolean | no | Accepted for compatibility; no effect on video. |
| `confirm_cost` | number | yes, on the second call | The quoted USD cost you accept. Omit it on the first call to get the quote. |
| `idempotency_key` | string, up to 64 chars | no | Retries with the same key never charge twice. |

### `edit_video`

**Paid; cost confirmation is mandatory.** Edits an existing video with `wan-3.0`: the source is read as a reference.
Mode `edit` rebuilds the scene; mode `extend` shoots the next scene. Source seconds are billed together with the
output. Returns a `job_id`; poll `get_result`. This tool appears in `tools/list` only while a model that edits video
is available.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string, up to 32 000 chars | yes | What to change in the video. |
| `model` | `"wan-3.0"` | no | Default `wan-3.0`. Renders a new clip of the chosen duration. |
| `source_generation_id` | string | one source is required | `job_id` of a completed video generation on this account. |
| `video_url` | string | one source is required | Public http(s) URL of the source video (mp4, mov, webm, mkv or avi, max 200 MB). Use instead of `source_generation_id`. |
| `source_ref` | string | no | Returned by the quote when `video_url` is used: pass it back with `confirm_cost` to reuse the downloaded clip. |
| `duration` | 4, 6, 8, 10, 15, 20 or 30 | no | Length of the output clip, default 8. Source + output must fit in 30 s. |
| `mode` | `"edit"` \| `"extend"` | no | Default `edit`. |
| `resolution` | `"480p"` \| `"720p"` \| `"1080p"` | no | Default `720p`. |
| `with_audio` | boolean | no | Default `true`; sound is free. Pass `false` for a silent clip. |
| `audio_prompt` | string, up to 500 chars | no | The desired sound. |
| `reference_audios` | array of strings, up to 5 | no | Voice samples for the characters, same forms and limits as in `generate_video` (not billed). The source clip is "Video 1"; the samples are "Audio 1", "Audio 2". |
| `confirm_cost` | number | yes, on the second call | The quoted USD cost you accept. |
| `idempotency_key` | string, up to 64 chars | no | Retries with the same key never charge twice. |

### `generate_speech`

**Paid**, per started block of transcript characters (see `list_models`), charged only after valid audio is
returned. Synchronous: returns a hosted audio URL directly, no `get_result` polling.

| `model` | Output | Price (2026-12-13) | What it does |
|---|---|---|---|
| `gemini-3.8-flash-tts` (default) | WAV | $0.003 per started 200 characters; $0.006 from 2027-01-01 | One Gemini voice, 130+ languages, automatic language detection or a BCP-47 `language_code`, natural-language `style` and inline tags such as `[whispers]` or `[laughs]`. |
| `gemini-3.1-flash-tts-preview` | WAV | $0.007 per started 200 characters | The same, plus exactly two dialogue `speakers`. Used when `speakers` is passed without `model`. |
| `eleven_v4_turbo` | MP3 | $0.004 per started 100 characters | One ElevenLabs voice by ID, up to 5 000 characters; no `style`, `speakers` or `language_code`. |

| Parameter | Type | Required | Description |
|---|---|---|---|
| `model` | enum | no | `gemini-3.8-flash-tts` (default), `gemini-3.1-flash-tts-preview` or `eleven_v4_turbo`. Only models available on the server are listed in the schema. |
| `text` | string, up to 6 000 chars | yes | Exact transcript. For dialogue, prefix every turn with the speaker name, e.g. `Sam: Hello.` Gemini: up to 8 000 UTF-8 bytes together with `style`; Eleven: up to 5 000 characters. |
| `style` | string, up to 1 500 chars | no | Gemini models only. Direction: persona, scene, emotion, accent, pace, pronunciation. |
| `voice` | string | no | Gemini: one of 30 prebuilt voices, default `Kore` (e.g. `Puck`, `Charon`, `Aoede`, `Zephyr`), ignored when `speakers` is set. Eleven: an ElevenLabs voice ID of 20 letters and digits, default `OZ0L6eISlOejga3XjDFt` (Talia); the catalog in `list_models` also lists Sarah `EXAVITQu4vr4xnSDxMaL` and Charlotte `XB0fDUnXU5powFXDhCwa`. |
| `language_code` | string | no | Gemini models only. Locale such as `en-US` or `ru-RU`. Omit for automatic detection. |
| `speakers` | array of exactly 2 `{ name, voice }` | no | `gemini-3.1-flash-tts-preview` only. Two dialogue speakers; `name` 1–40 chars, `voice` from the Gemini list. Their names must prefix the turns in `text`. |
| `idempotency_key` | string, up to 64 chars | no | Retries with the same key never charge twice. |

### `get_result`

**Free.** Status and result of a job started with `generate_image`, `edit_image`, `generate_video` or `edit_video`.
Waits up to `wait_seconds` for completion (long poll). On success it returns the media URLs (valid 24 h; call again
for fresh links), the charged cost and the available balance, plus a small inline preview for images. A failed job
returns an `error_code`, a message and a next step, and shows that nothing was charged. Poll roughly every 10–15 s for
videos.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | yes | The job to check. |
| `wait_seconds` | integer 0–30 | no | How long to wait server-side before answering. Default 15. |

### `list_generations`

**Free.** This account's recent generations from the website, the API and MCP: id, type, model, status, cost and a
prompt preview. Use it to find a `job_id` for `get_result` or a source for `edit_image` / `edit_video`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer 1–50 | no | Default 10. |
| `type` | `"image"` \| `"video"` \| `"speech"` | no | Filter by media type. |
| `status` | `"processing"` \| `"completed"` \| `"failed"` | no | Filter by status. |
| `before` | string (ISO date) | no | List generations created before it (`next_before` of the previous page). |

---

## Second-opinion server

Endpoint `https://tokenomat.ai/api/mcp/second-opinion`. Every tool is **paid**: each call is billed from the Tokenomat
balance at the models' list prices, and the result includes the cost per step, the total and the models that
answered. A key needs the `gateway` and `mcp` scopes; an OAuth token must be issued for this server. Model ids come
from `list_models` of the account server.

Shared parameters of all four tools:

| Parameter | Type | Description |
|---|---|---|
| `max_usd` | number 0.001–10 | Max price of this call in USD across all internal model calls (default 0.50). The call stops with an error instead of exceeding it. |
| `max_output_tokens` | integer 64–32 000 | Max output tokens per model answer (default 4000). |

If the answer was cut by `max_output_tokens` or `max_usd`, the result says so. If a model call fails, only completed
model calls are billed.

### `advise`

Asks a stronger model for a concise engineering second opinion. The answer gives the risk, a recommendation, a check
to run and a verdict: `proceed`, `revise` or `stop`. Without `advisor`, the advisor model comes from the key settings
or is picked automatically as a model stronger than `executor_model`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `question` | string | yes | A concise question. |
| `context` | string | yes | The relevant plan, diff, errors or excerpts. |
| `stage` | `"plan"` \| `"stuck"` \| `"before_done"` \| `"other"` | no | Where the agent is in the task. |
| `advisor` | string | no | Model id or `auto` (default). |
| `executor_model` | string | no | The model doing the work, so the advisor can be stronger than it. |
| `max_usd`, `max_output_tokens` | | no | See above. |

```json
{ "name": "advise", "arguments": { "question": "Is this migration safe to run online?", "context": "<plan and the SQL>", "stage": "plan" } }
```

### `ask_model`

Asks one specific model from the Tokenomat catalog (for example `gpt-6.2-sol`, `claude-opus-5-6` or
`claude-haiku-5-5`) for a second opinion.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `model` | string | yes | Model id from the Tokenomat catalog. |
| `prompt` | string | yes | The question or task for the model. |
| `context` | string | no | Code, logs, the current plan, your draft answer. |
| `system` | string | no | System prompt (default: a senior expert giving a second opinion). |
| `max_usd`, `max_output_tokens` | | no | See above. |

### `consensus`

Asks 2–3 distinct models the same question in parallel and returns every answer plus a synthesis: the best-supported
answer, agreements and disagreements. Defaults: `gpt-6.2-sol`, `claude-sonnet-5-6`, `claude-haiku-5-5`; the synthesis
is written by `claude-sonnet-5-6`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string | yes | The question. |
| `context` | string | no | Context shared with all models. |
| `models` | array of 2–3 strings | no | Distinct model ids (default: the three above). |
| `summarizer` | string | no | Model that writes the synthesis (default `claude-sonnet-5-6`). |
| `max_usd`, `max_output_tokens` | | no | See above. `max_usd` covers all models and the synthesis together. |

### `review_diff`

Code review of a unified diff by another model (default `gpt-6.2-sol`). It suggests findings to verify (bugs,
boundary errors, concurrency, leaks, security) with lines, severity and fixes, or answers `NO_ISSUES`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `diff` | string | yes | Unified diff (`git diff` output). |
| `context` | string | no | What the change is supposed to do (PR description). |
| `focus` | string | no | Optional focus, e.g. `concurrency` or `SQL injection`. |
| `model` | string | no | Reviewer model id (default `gpt-6.2-sol`). |
| `max_usd`, `max_output_tokens` | | no | See above. |

---

## Reading the schemas yourself

`tools/list` needs no credentials:

```bash
curl -s https://tokenomat.ai/api/mcp/media \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

The media server builds its schemas from the models that are available at the moment of the request, so model enums
can change without a new documentation release.
