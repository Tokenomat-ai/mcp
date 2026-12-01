# Authentication

Every Tokenomat MCP server accepts two kinds of credentials, both sent as a Bearer token:

| Method | Best for | What you do |
|---|---|---|
| **OAuth 2.1** | claude.ai, Claude Desktop, Claude Code, ChatGPT, MCP Inspector and other OAuth-capable clients | add the server URL, sign in to your Tokenomat account, approve access. Nothing to copy. |
| **API key** (`tm_live_…`) | Cursor, VS Code, Windsurf, Codex, scripts, CI | create a key on the [API keys page](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme) and put it in the client config |

- **Endpoints:** `https://tokenomat.ai/api/mcp` (account), `https://tokenomat.ai/api/mcp/media` (media),
  `https://tokenomat.ai/api/mcp/second-opinion` (second opinion)
- **Transport:** streamable HTTP, stateless JSON-RPC over `POST`. No sessions; `GET` and `DELETE` return `405`.
- **Header:** `Authorization: Bearer <token>`

Both methods lead to the same account: the same balance, the same usage log and the same limits.

## What works without credentials

| JSON-RPC method | Without a credential |
|---|---|
| `tools/list`, `ping`, `prompts/list`, `resources/list` | answered (prompts and resources are empty lists) |
| `notifications/initialized` | accepted with HTTP `202` and no body |
| `initialize`, `tools/call`, any other method | HTTP `401` with a `WWW-Authenticate` challenge |

So a client or a catalog can read the tool list before signing in, and an OAuth-capable client learns from the `401`
on `initialize` that the server uses OAuth. A successful anonymous `tools/list` does not prove that a credential
works: test with `initialize` or a free tool call.

Anonymous requests are rate-limited per IP address and limited in body size (see
[troubleshooting.md](./troubleshooting.md#rate-limits)).

## OAuth 2.1

The servers implement the [MCP authorization spec](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization):
OAuth 2.1 with PKCE (S256 only), dynamic client registration (RFC 7591), protected resource metadata (RFC 9728),
authorization server metadata (RFC 8414) and resource indicators (RFC 8707).

The flow in an OAuth-capable client:

1. Add the server URL, for example `https://tokenomat.ai/api/mcp`.
2. The unauthenticated `initialize` receives HTTP `401` with a challenge that points to the server's protected
   resource metadata:

   ```
   HTTP/1.1 401 Unauthorized
   WWW-Authenticate: Bearer realm="tokenomat", error_description="Authentication required. …", resource_metadata="https://tokenomat.ai/.well-known/oauth-protected-resource/api/mcp", scope="mcp"
   ```

3. The client reads the metadata, discovers the authorization server and registers itself at the registration
   endpoint.
4. The client creates an S256 PKCE challenge and opens the Tokenomat authorization page in a browser.
5. You sign in (or create an account) and approve access. For the media and second-opinion servers the consent screen
   warns that the connection can spend your balance.
6. The client exchanges the authorization code, its PKCE verifier and the `resource` for an access token, and sends
   it as `Authorization: Bearer <access-token>`. It refreshes the token with the refresh-token grant.

The connection then appears on the [API keys page](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme)
of your account, next to your keys. You can set its budget and daily limit there, or disconnect it at any time;
disconnecting revokes its tokens.

### One protected resource per server

Each server is a separate OAuth resource with its own metadata document:

| Server | Resource | Protected resource metadata |
|---|---|---|
| Account | `https://tokenomat.ai/api/mcp` | `https://tokenomat.ai/.well-known/oauth-protected-resource/api/mcp` |
| Media | `https://tokenomat.ai/api/mcp/media` | `https://tokenomat.ai/.well-known/oauth-protected-resource/api/mcp/media` |
| Second opinion | `https://tokenomat.ai/api/mcp/second-opinion` | `https://tokenomat.ai/.well-known/oauth-protected-resource/api/mcp/second-opinion` |

A token for a paid server is issued only when that server is named as the `resource` in the authorization request,
and each paid server accepts only tokens issued for it. Approving the read-only account server therefore never lets a
client spend your balance. Connect each server you want separately; a client that adds a server by its URL does this
automatically.

The bare `https://tokenomat.ai/.well-known/oauth-protected-resource` returns `404` on purpose: the domain root is not
an MCP resource. The 404 body and its `Link` header point to the metadata of the account server.

### Discovery endpoints

| Document | URL |
|---|---|
| Authorization server metadata (RFC 8414) | `https://tokenomat.ai/.well-known/oauth-authorization-server` |
| Dynamic client registration (RFC 7591) | `POST https://tokenomat.ai/api/oauth/register` |
| Authorization endpoint | `https://tokenomat.ai/oauth/authorize` |
| Token endpoint | `POST https://tokenomat.ai/api/oauth/token` |
| Revocation endpoint (RFC 7009) | `POST https://tokenomat.ai/api/oauth/revoke` |

### Details for client implementers

- **Scopes:** `mcp` (tool access on behalf of the signed-in user). Request `offline_access` as well to receive a
  refresh token.
- **PKCE:** required, `S256` only; `plain` is rejected.
- **`resource`:** send the exact server URL (for example `https://tokenomat.ai/api/mcp/media`) on both the
  authorization and the token request. Tokens are audience-bound to that server.
- **Grants:** `authorization_code` and `refresh_token`. There is no `client_credentials` grant: every connection
  needs a user's consent.
- **Client authentication:** `none` for public clients, or `client_secret_post` / `client_secret_basic` for clients
  that received a secret at registration.
- **Redirect URIs:** `https`, or `http` on a loopback address (`127.0.0.1`, `localhost`, `[::1]`) for native clients.
- **Request bodies:** the token and revocation endpoints take `application/x-www-form-urlencoded`; the registration
  endpoint takes `application/json`.
- **Lifetimes:** access tokens last one hour; refresh tokens last 90 days.

## API keys

### Create a key

1. Sign in at [tokenomat.ai](https://tokenomat.ai/?utm_source=github&utm_medium=mcp_readme) (or create an account).
2. Open the [API keys page](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme).
3. Create a key and copy it immediately: it is shown **once** and cannot be retrieved later.

A key looks like `tm_live_` followed by 40 hexadecimal characters. It is the same key you use for the Tokenomat
gateway in Claude Code, Codex and other agents.

### Use the key

```
Authorization: Bearer tm_live_YOUR_KEY
```

Quick check with `curl` (`get_account` is free):

```bash
curl -s https://tokenomat.ai/api/mcp \
  -H "Authorization: Bearer tm_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_account","arguments":{}}}'
```

Ready-to-paste client configs are in [`examples/`](../examples).

### Key scopes

| Server | Required key scopes |
|---|---|
| Account (`/api/mcp`) | `mcp` |
| Media (`/api/mcp/media`) | `mcp` and `gateway` (spending the balance) |
| Second opinion (`/api/mcp/second-opinion`) | `mcp` and `gateway` |

New keys have both scopes. A key without a required scope receives HTTP `403` with
`error="insufficient_scope"`.

### How keys work

- **Hashed at rest.** Only a SHA-256 hash of the key is stored. A lost key cannot be recovered: create a new one and
  revoke the old one.
- **Billed to your account.** Everything a key spends comes from the balance of the account that owns it and appears
  in that account's usage log.
- **Many keys per account.** Give each client, machine or project its own key so you can limit and revoke them
  independently.

## What the servers can and cannot do

- The **account server is read-only.** It reads the balance, prices and usage of the calling key, explains charges
  and estimates costs. It never charges anything.
- The **media and second-opinion servers spend the balance**, but only for the generations and model calls you ask
  for, within the limits below.
- **No server can manage keys or limits.** Issuing and revoking keys, budgets, daily caps, allowed models, projects
  and OAuth connections are managed only in the web account, signed in as the account owner, never through MCP or a
  model context.

## Limits on spending

Set them in the web account for each key or OAuth connection:

- **Lifetime budget** and **daily cap** (UTC day). When reached, paid calls are refused before anything is charged.
  A new OAuth connection has neither until you set them.
- **Allowed models** for a key.
- **Project limits:** a project groups keys under a shared budget and daily cap.

The second-opinion tools are also capped per call by `max_usd`, and video and batch generations need an explicit
`confirm_cost`. See [pricing.md](./pricing.md).

## Rotation and revocation

- **Revoke** a key, or disconnect an OAuth connection, on the API keys page. It stops working immediately.
- **Rotate** by creating a new key, updating the client config, then revoking the old key.
- If a credential may have leaked, revoke it first, then investigate. A leaked key can spend the balance up to its
  limits.

## Keeping credentials safe

- Treat a key like a password: anyone with it can spend your balance.
- Never commit keys. Use placeholders such as `tm_live_YOUR_KEY` in configs you check in; this repository's
  `.gitignore` excludes `.env` files.
- Prefer client features that keep the key out of plain files, such as an environment variable
  (`bearer_token_env_var` in Codex) or VS Code's encrypted `promptString` input
  ([`examples/vscode.json`](../examples/vscode.json)).
- Where OAuth is available, prefer it: no long-lived key sits in a config file, and access tokens expire.
- Set budgets and daily caps on keys used by agents.
