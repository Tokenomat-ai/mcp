# Claude Code setup

The Tokenomat MCP servers are remote (streamable HTTP) servers, so Claude Code talks to them directly: no local
process and no `npx`.

## Add the servers (OAuth)

```bash
# Account: balance, models and prices, usage (read-only, free)
claude mcp add --transport http tokenomat https://tokenomat.ai/api/mcp

# Images, video and speech (paid)
claude mcp add --transport http tokenomat-media https://tokenomat.ai/api/mcp/media

# Second opinion from other models (paid)
claude mcp add --transport http tokenomat-second-opinion https://tokenomat.ai/api/mcp/second-opinion
```

Add only the servers you need. Then run `/mcp` inside Claude Code, select each server and choose **Authenticate**.
Claude Code opens the Tokenomat sign-in and consent page; for the paid servers the consent screen warns about
spending. No API key is required.

By default `claude mcp add` writes to the **local** (per-project) config. To make a server available in every
project, add `--scope user`:

```bash
claude mcp add --transport http tokenomat https://tokenomat.ai/api/mcp --scope user
```

## API key instead of OAuth

For CI or another non-interactive environment, create a key on the
[API keys page](https://tokenomat.ai/profile/keys?utm_source=github&utm_medium=mcp_readme) and pass it as a header:

```bash
claude mcp add --transport http tokenomat https://tokenomat.ai/api/mcp \
  --header "Authorization: Bearer tm_live_YOUR_KEY"

claude mcp add --transport http tokenomat-media https://tokenomat.ai/api/mcp/media \
  --header "Authorization: Bearer tm_live_YOUR_KEY"

claude mcp add --transport http tokenomat-second-opinion https://tokenomat.ai/api/mcp/second-opinion \
  --header "Authorization: Bearer tm_live_YOUR_KEY"
```

It is the same `tm_live_` key you can use for the Tokenomat gateway. The paid servers need a key with the `gateway`
and `mcp` scopes; new keys have both.

## Verify

```bash
claude mcp list
```

The servers should be listed as connected. In a session, ask Claude, for example, "what is my Tokenomat balance?"
(calls `get_account`) or "list the Tokenomat image models and prices" (calls `list_models` on the media server).

## Remove

```bash
claude mcp remove tokenomat
claude mcp remove tokenomat-media
claude mcp remove tokenomat-second-opinion
```

## Notes

- With the API-key form, the key is stored in Claude Code's MCP config. Treat that file like a secret; see
  [`../docs/authentication.md`](../docs/authentication.md).
- Have the agent call `get_account` and `list_models` first: both are free and give it the balance and live prices
  before it spends anything.
- Set a budget and a daily cap for the key or OAuth connection in the web account if an agent uses the paid servers
  unattended.
