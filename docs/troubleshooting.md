# Troubleshooting

Errors come from two layers:

- **Transport and auth errors:** an HTTP status plus a JSON-RPC `error` object, for example a bad key, a rate limit
  or a malformed request.
- **Tool errors:** a normal JSON-RPC result with `isError: true` and a JSON body with `error_code`, `message` and
  `next_step`. Read `next_step` first: it says what to do.

## Connection and authentication

### 401 Unauthorized

```json
{ "jsonrpc": "2.0", "id": null, "error": { "code": -32001, "message": "…" } }
```

The response carries `WWW-Authenticate: Bearer realm="tokenomat", …, resource_metadata="…"`; an OAuth-capable client
uses it to start sign-in. Causes:

- **No credential** on `initialize` or `tools/call`. Connect with OAuth or add an API key.
- **Wrong scheme.** The header must be `Authorization: Bearer <token>`.
- **Malformed key.** Keys are `tm_live_` followed by 40 hexadecimal characters. Check for spaces, quotes or a
  truncated copy.
- **Unknown or revoked key**, or an **expired key**. Create a new key on the
  [API keys page](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme) and update the client.
- **Revoked OAuth connection** ("This connection was revoked"). Reconnect the app.
- **Expired OAuth access token.** Clients refresh it automatically; if the refresh fails, reconnect.
- **An OAuth token issued for another server.** Each server accepts only tokens issued for its own URL. Connect the
  server by its own URL so the client requests a token for it.
- **Blocked account.** Contact [support@tokenomat.ai](mailto:support@tokenomat.ai).

`ping` and `tools/list` answer without credentials, so a working `tools/list` does not prove that your credential
works. Test with `initialize` or a free tool call:

```bash
curl -s https://tokenomat.ai/api/mcp \
  -H "Authorization: Bearer tm_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_account","arguments":{}}}'
```

### 403 `insufficient_scope`

The key lacks a scope the server needs. The media and second-opinion servers spend the balance, so their keys need
both the `mcp` and the `gateway` scope; the account server needs `mcp`. New keys have both. Use a key that has them.

### HTML instead of JSON, or "not an MCP endpoint"

Use the endpoint URLs: `https://tokenomat.ai/api/mcp`, `https://tokenomat.ai/api/mcp/media`,
`https://tokenomat.ai/api/mcp/second-opinion`. The page at
[tokenomat.ai/mcp](https://tokenomat.ai/mcp?utm_source=github&utm_medium=mcp_readme) is human documentation. Configure
the client for a remote HTTP (streamable HTTP) server, not a local stdio command (except through the `mcp-remote`
bridge).

### 405 on GET or DELETE

Expected. The servers are stateless: they accept JSON-RPC over `POST` only. There are no server-initiated streams and
no sessions to terminate.

### 400 Parse error or Invalid Request

The body must be valid JSON-RPC 2.0 (`{"jsonrpc":"2.0", …}`). A batch may hold at most 20 messages; an empty batch
or a larger one is rejected as a whole.

### 413 Request body too large

Request bodies are limited per server:

| Server | Body limit with a credential |
|---|---|
| Account | 256 KB |
| Second opinion | 1 MB (diffs, logs and code in `context`) |
| Media | 40 MB (inline `data:` images and audio) |
| Any server without a credential | 64 KB |

For media, prefer a `job_id` of an earlier generation or a public URL over inline base64; a single inline image is
limited to 10 MB, and a `video_url` source to 200 MB. For the second-opinion server, send the relevant excerpt rather
than whole files: `max_usd` caps the cost of a call anyway.

<a id="rate-limits"></a>

## Rate limits

| Limit | Default | Response |
|---|---|---|
| Tool calls per key or OAuth connection, account server | 20 per minute | tool error `RATE_LIMITED` |
| Tool calls per key or OAuth connection, media server | 30 per minute | tool error `RATE_LIMITED` |
| Tool calls per key or OAuth connection, second-opinion server | 10 per minute | tool error `RATE_LIMITED` |
| Media generation starts | separate per-user limits, lower for video | tool error `RATE_LIMITED` |
| Video downloads by URL (`video_url`, `reference_videos`) | separate per-user limit | tool error `RATE_LIMITED` |
| All requests per key | a multiple of the tool-call limit | HTTP `429`, `Retry-After: 60` |
| Anonymous requests per IP | 30 per minute | HTTP `429`, `Retry-After: 60` |

The message of a rate-limit error names the effective limit. Wait for the indicated time (about a minute) and retry
with backoff. When polling `get_result`, use `wait_seconds` (long poll) and check videos every 10–15 seconds instead
of polling in a tight loop. When a video download limit is hit, reuse `source_ref` or `reference_video_refs` from the
previous quote instead of downloading the clip again.

## Balance and limits

### `INSUFFICIENT_BALANCE`

The balance is too low for the call. Nothing was charged. The error includes a top-up link
([tokenomat.ai/profile/billing](https://tokenomat.ai/profile/billing?utm_source=github&utm_medium=mcp_readme)); add
funds and repeat the call. For a call that needs `confirm_cost`, request a fresh quote first. You can call `top_up` on
the account server at any time.

On the second-opinion server the same code is returned when the key's or connection's budget is exhausted; the next
step names both options (top up or raise the budget).

### `LIMIT_REACHED`

The key, OAuth connection or project reached its lifetime budget or its daily cap (UTC day). Nothing was charged.
Raise the limit in the web account or wait until the next UTC day. Adding balance does not reset a daily cap. Free
tools keep working.

## Tool error codes

| `error_code` | Server | Meaning | What to do |
|---|---|---|---|
| `INVALID_PARAMS` | all | Bad, missing or incompatible arguments, an unknown tool, or a model or mode that is not available right now. Nothing was charged. | Fix the arguments. For media, check `list_models` for valid combinations of model, resolution, duration and inputs. |
| `NOT_FOUND` | all | No such request, generation or model for this account; on the account server also "Model advice is turned off" from `recommend_model`. | Take IDs from `get_usage` or `list_generations`; model ids from `list_models`. |
| `INSUFFICIENT_BALANCE` | media, second opinion | Balance too low (second opinion: or budget exhausted). | Top up, then retry. |
| `LIMIT_REACHED` | media | Key, connection or project limit reached. | Raise the limit or wait for the next UTC day. |
| `PRICE_CHANGED` | media | The current price is higher than the `confirm_cost` you sent. Nothing was charged. | Call again without `confirm_cost` for a fresh quote. |
| `IDEMPOTENCY_CONFLICT` | media | The `idempotency_key` was already used with different parameters. | Use a new key for different parameters. |
| `RATE_LIMITED` | all | Too many calls. | Wait about a minute and retry. |
| `SAFETY_FILTERED` | media | The model's content filter refused the prompt, an input image or the result. You were not charged. | Read the message and `next_step`: rephrase, replace the input image, or try another model. |
| `GENERATION_FAILED` | media | The job failed or timed out. You were not charged. | Retry once; if it fails again, change the prompt, the resolution or the model. |
| `SERVICE_UNAVAILABLE` | media | The model is temporarily unavailable or out of capacity, or the service is busy processing input files. Nothing was charged. | Retry in a minute or two, or use another model. |
| `MAINTENANCE` | media | Service under maintenance. | Retry in a few minutes. |
| `ACCOUNT_BLOCKED` | media | The account is blocked. | Contact support. |
| `FORBIDDEN` | second opinion | The key or connection is not allowed to make the call. | Check the key or connection in the web account. |
| `UPSTREAM_ERROR` | second opinion | A model call failed or the service did not respond. | Retry later or pick another model. Only completed model calls were billed. |
| `INTERNAL_ERROR` | all | Unexpected server error. | Retry; if it persists, contact support. |

## Media specifics

- **A model is missing from `list_models` or rejected as "not available right now".** The catalog lists only models
  that can run at the moment; a model can be paused temporarily. Pick another model from the live list.
- **Panoramic ratios.** `1:4`, `4:1`, `1:8`, `8:1` work only on the Nano Banana models, `9:21` only on
  `nano-banana-2-1`.
- **`seed` rejected.** `nano-banana-2-1` does not accept `seed`; GPT Image models ignore it.
- **`first_frame` with `reference_videos` or `reference_audios`.** Not supported on `wan-3.0`; use one or the other.
- **Local file paths** cannot be read by a remote server. Pass a `job_id`, a public URL or inline base64.
- **Expired links.** Media URLs last 24 hours; call `get_result` for fresh links. Files are kept for 30 days after
  creation.
- **`edit_video` is missing from `tools/list`.** It is listed only while a model that edits video is available.

## Second-opinion specifics

- **"answer truncated by max_output_tokens or max_usd".** Raise `max_output_tokens` or `max_usd`, or shorten the
  context.
- **The call stops at `max_usd`.** That is the cap working as intended; raise `max_usd` (at most $10) if the task
  needs more.
- **Unknown model.** Use model ids from `list_models` on the account server.

## Still stuck

Write to [support@tokenomat.ai](mailto:support@tokenomat.ai) with the time of the call, the server, the tool name
and the `request_id` or `job_id` if you have one. Never send your API key.
