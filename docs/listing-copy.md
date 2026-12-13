# Canonical listing copy

The source of truth for catalog cards (MCP Registry, Smithery, Glama, mcp.so, PulseMCP, LobeHub and others). Use the
texts as written. They contain no prices, tool counts or model counts on purpose; the free `list_models` tools are
the live source for models and prices.

Character counts are Unicode characters including spaces and the final period. The registry `description` field is
limited to 100 characters.

Links in catalog fields that accept URLs:

- Website: [https://tokenomat.ai/?utm_source=github&utm_medium=mcp_readme](https://tokenomat.ai/?utm_source=github&utm_medium=mcp_readme)
- Documentation: [https://tokenomat.ai/mcp?utm_source=github&utm_medium=mcp_readme](https://tokenomat.ai/mcp?utm_source=github&utm_medium=mcp_readme)
- API keys: [https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme)
- Repository: [https://github.com/Tokenomat-ai/mcp](https://github.com/Tokenomat-ai/mcp)
- Support: [support@tokenomat.ai](mailto:support@tokenomat.ai)
- License: MIT

---

## Repository as a whole

**Name:** Tokenomat MCP Servers

**Short description (98 characters):**

Tokenomat MCP servers: account and LLM prices, image/video/speech generation, paid second opinion.

**Description (151 characters):**

Three hosted MCP servers for Tokenomat: account and LLM prices (free), image, video and speech generation, and a paid second opinion from other models.

**Long description:**

Tokenomat is a pay-as-you-go API gateway for coding agents: one API key for Claude, GPT and Gemini models at the
developers' list prices, with one prepaid USD balance. Its three hosted MCP servers bring the same account into any
MCP client (Claude Code, Claude Desktop, claude.ai, Cursor, VS Code, Windsurf, Codex) over streamable HTTP, with
nothing to install.

The account server is free and read-only: balance and key limits, models and prices, usage by key, a breakdown of
any charge, a cost estimate before a request and a top-up link. The media server generates and edits images, video
and speech, quotes video and batch jobs before charging and does not charge failed generations. The second-opinion
server lets an agent ask a stronger model for advice, have a diff reviewed, or get a synthesis from several models,
with a per-call price cap.

Connect with OAuth 2.1 (sign in, nothing to copy) or a `tm_live_` API key. Each server is a separate OAuth resource,
so approving the read-only server never grants spending. Keys, budgets and daily caps are managed only in the web
account.

**Tags:** `api-gateway`, `llm`, `claude`, `gpt`, `gemini`, `image-generation`, `video-generation`,
`text-to-speech`, `code-review`, `second-opinion`, `billing`, `usage`, `remote`, `oauth`

**Categories:** Developer Tools; AI / LLM Gateways; Media Generation

---

## Account server: `ai.tokenomat/account`

**Name:** Tokenomat Account

**Endpoint:** `https://tokenomat.ai/api/mcp`

**Short description (97 characters):**

Free read-only Tokenomat account tools: balance, LLM prices, usage by key, bills, cost estimates.

**Description (147 characters):**

Read-only tools for a Tokenomat account: balance and key limits, LLM prices, usage by key, bill breakdown, cost simulation and a top-up link. Free.

**Long description:**

The Tokenomat account server gives a coding agent a read-only view of the Tokenomat account it works for. It returns
the balance and the calling key's budget and daily cap, the models available through the gateway with their prices
per 1M tokens and supported protocols, and the key's spending by model for a day, a week or a month.

It also explains a single charge (token categories, cache savings, orchestration steps), estimates a request before
it is sent and checks it against the balance, the budgets and the allowed models, suggests a cheaper model for the
account's typical tasks when model advice is enabled, and returns a link to top up the balance. Every tool is free.

The server cannot change anything: keys, budgets, daily caps and allowed models are managed only in the web account.
Connect with OAuth 2.1 or a `tm_live_` API key.

**Tools:**

- `get_account`: balance (paid, bonus, reserved, available) and this key's name, budget, daily cap and spend; free.
- `list_models`: models with USD prices per 1M tokens and supported protocols; free.
- `get_usage`: this key's spending by model for a day, week or month, plus recent requests; free.
- `explain_bill`: breakdown of one charged request; free.
- `simulate_route`: cost estimate and limit check without a model call; free.
- `recommend_model`: a cheaper model for the account's typical tasks, when model advice is enabled; free.
- `top_up`: link to top up the balance in the web account; free.

**Tags:** `account`, `billing`, `usage`, `pricing`, `llm`, `api-gateway`, `read-only`, `remote`, `oauth`

---

## Media server: `ai.tokenomat/media`

**Name:** Tokenomat Image, Video & Speech

**Endpoint:** `https://tokenomat.ai/api/mcp/media`

**Short description (97 characters):**

Images, video and speech for agents: Nano Banana, GPT Image, Veo, Wan, Gemini TTS. Pay as you go.

**Description (159 characters):**

Generate and edit images, video and speech from an AI agent: Nano Banana, GPT Image 2.6, Veo 3.1, Wan 3.0, Gemini TTS. Paid from one prepaid Tokenomat balance.

**Long description:**

The Tokenomat media server lets an MCP client create images, video and speech, billed from the same prepaid balance
as the Tokenomat API gateway. Image models include Google Nano Banana, OpenAI GPT Image 2.6 and Alibaba Qwen Image;
video models include Google Veo 3.1 and Gemini Omni Flash, Alibaba Wan 3.0 and xAI Grok Imagine Video; speech uses
Gemini 3.8 Flash TTS, Gemini 3.1 Flash TTS for a two-speaker dialogue, or Eleven v4 Turbo with ElevenLabs voices.

Images take reference images and can be edited turn by turn; video can start from a first frame, end on a last frame,
keep a subject consistent with reference images, and on Wan 3.0 read reference clips and voice samples or rework an
existing clip. Image and video jobs are asynchronous: a call returns a job ID, and a free polling tool returns the
media, the charged cost and the balance.

The free `list_models` tool returns current prices before anything is generated. Video jobs, video edits and image
batches return a quote and charge nothing until confirmed, retries with an idempotency key never charge twice, and
failed generations are not charged. Connect with OAuth 2.1 (the consent screen warns about spending) or a `tm_live_`
key with the `gateway` scope.

**Tools:**

- `list_models`: image, video and speech models with current USD prices and constraints; free.
- `generate_image`: text-to-image with Nano Banana, GPT Image 2.6 or Qwen Image, up to 4 variants, reference images; paid.
- `edit_image`: edit a completed image with a text instruction (Nano Banana); paid.
- `generate_video`: video with Veo 3.1, Gemini Omni Flash, Wan 3.0 or Grok Imagine Video, quoted before it starts; paid.
- `edit_video`: rework an existing clip or shoot the next scene with Wan 3.0, quoted before it starts; paid.
- `generate_speech`: speech with Gemini 3.8 Flash TTS (WAV), Gemini 3.1 Flash TTS dialogue (WAV) or Eleven v4 Turbo (MP3), returns the audio URL; paid.
- `get_result`: status and media URLs of an image or video job, with cost and balance; free.
- `list_generations`: recent generations of the account; free.

**Tags:** `image-generation`, `video-generation`, `text-to-speech`, `nano-banana`, `gpt-image`, `veo`, `wan`,
`gemini-tts`, `media`, `remote`, `oauth`, `pay-as-you-go`

---

## Second-opinion server: `ai.tokenomat/second-opinion`

**Name:** Tokenomat Second Opinion

**Endpoint:** `https://tokenomat.ai/api/mcp/second-opinion`

**Short description (97 characters):**

Paid second opinion for coding agents: engineering advice, diff review and multi-model consensus.

**Description (159 characters):**

A stronger model reviews your agent's plan or diff, or 2-3 models answer and a synthesis is written. Paid per call from a Tokenomat balance, capped by max_usd.

**Long description:**

The Tokenomat second-opinion server lets a coding agent consult other models in the middle of a task. `advise` asks a
stronger model for a short engineering opinion with a verdict (proceed, revise or stop) when the agent is planning,
stuck or about to declare work done. `review_diff` has another model review a unified diff and return findings with
lines, severity and fixes. `ask_model` asks one chosen catalog model, and `consensus` asks two or three different
models in parallel and writes a synthesis of where they agree and differ.

Every call is paid from the Tokenomat balance at the models' list prices. Each call is capped by its `max_usd`, and
the result shows the cost of every step, the total and the models that answered; if a model call fails, only the
completed calls are billed. Model IDs and prices come from the free account server.

Connect with OAuth 2.1 (the consent screen warns about spending) or a `tm_live_` key with the `gateway` scope.
Budgets and daily caps for the key or connection are set in the web account.

**Tools:**

- `advise`: engineering second opinion from a stronger model with a proceed / revise / stop verdict; paid.
- `ask_model`: ask one specific catalog model; paid.
- `consensus`: 2–3 models answer in parallel, plus a synthesis; paid.
- `review_diff`: code review of a unified diff by another model; paid.

**Tags:** `code-review`, `second-opinion`, `consensus`, `llm`, `claude`, `gpt`, `coding-agents`, `remote`, `oauth`

---

## Connection snippets

The OAuth form comes first. Do not add an `Authorization` header to it: the client discovers OAuth from the server
and stores and refreshes the token itself. The examples use the account server; for the other servers replace the
name and the URL:

| Server | Name | URL |
|---|---|---|
| Account | `tokenomat` | `https://tokenomat.ai/api/mcp` |
| Media | `tokenomat-media` | `https://tokenomat.ai/api/mcp/media` |
| Second opinion | `tokenomat-second-opinion` | `https://tokenomat.ai/api/mcp/second-opinion` |

### claude.ai and Claude Desktop

`Settings → Connectors → Add custom connector`, URL `https://tokenomat.ai/api/mcp`, then **Connect** and approve
access.

### Claude Code

OAuth (then run `/mcp` and choose **Authenticate**):

```bash
claude mcp add --transport http tokenomat https://tokenomat.ai/api/mcp
```

API key:

```bash
claude mcp add --transport http tokenomat https://tokenomat.ai/api/mcp \
  --header "Authorization: Bearer tm_live_YOUR_KEY"
```

### Claude Desktop config file (`mcp-remote` bridge)

```json
{
  "mcpServers": {
    "tokenomat": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tokenomat.ai/api/mcp"]
    }
  }
}
```

API key through the bridge:

```json
{
  "mcpServers": {
    "tokenomat": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://tokenomat.ai/api/mcp",
        "--header", "Authorization: Bearer tm_live_YOUR_KEY"
      ]
    }
  }
}
```

### Cursor

```json
{
  "mcpServers": {
    "tokenomat": {
      "url": "https://tokenomat.ai/api/mcp",
      "headers": { "Authorization": "Bearer tm_live_YOUR_KEY" }
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "tokenomat": {
      "type": "http",
      "url": "https://tokenomat.ai/api/mcp",
      "headers": { "Authorization": "Bearer ${input:tokenomat-api-key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "tokenomat-api-key", "description": "Tokenomat API key (tm_live_…)", "password": true }
  ]
}
```

### Windsurf

```json
{
  "mcpServers": {
    "tokenomat": {
      "serverUrl": "https://tokenomat.ai/api/mcp",
      "headers": { "Authorization": "Bearer tm_live_YOUR_KEY" }
    }
  }
}
```

### Codex

`~/.codex/config.toml`, with the key in the `TOKENOMAT_API_KEY` environment variable:

```toml
[mcp_servers.tokenomat]
url = "https://tokenomat.ai/api/mcp"
bearer_token_env_var = "TOKENOMAT_API_KEY"
```

---

## FAQ

### Do I need an API key?

Not in an OAuth-capable client: add the server URL, sign in and approve access. Create a `tm_live_` key for Cursor,
VS Code, Windsurf, Codex, scripts or CI.

### Is there a subscription?

No. Calls are charged against a prepaid balance, topped up by PayPal (account or card) or with crypto stablecoins.

### How much does it cost?

The account server is free. Prices for LLM calls and for media are returned live by the free `list_models` tools
(account server for LLMs, media server for images, video and speech). LLMs are charged at the developers' list
prices.

### Can an agent spend without my confirmation?

The account server never spends. On the media server, video jobs, video edits and image batches return a quote and
charge nothing until confirmed. On the second-opinion server each call is capped by `max_usd`. Budgets and daily caps
per key or connection are set in the web account.

### What happens if a generation fails?

It is not charged: the price held at the start is released.

### Which URL should I configure?

The endpoints under `/api/mcp`. The page [tokenomat.ai/mcp](https://tokenomat.ai/mcp?utm_source=github&utm_medium=mcp_readme)
is human documentation, not an MCP endpoint.
