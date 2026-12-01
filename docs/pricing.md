# Pricing and billing

Tokenomat is pay-as-you-go. There is one prepaid USD balance per account; the gateway and all three MCP servers
charge it. No subscription is required. This page explains how charges work; it deliberately contains no price
tables, because prices change. The live numbers always come from the free `list_models` tools.

## What is free and what is paid

| Server | Free | Paid |
|---|---|---|
| Account (`/api/mcp`) | every tool: `get_account`, `list_models`, `get_usage`, `explain_bill`, `simulate_route`, `recommend_model`, `top_up` | nothing |
| Media (`/api/mcp/media`) | `list_models`, `get_result`, `list_generations`, quotes (the first call of `generate_video`, `edit_video` and image batches) | `generate_image`, `edit_image`, `generate_video`, `edit_video`, `generate_speech` |
| Second opinion (`/api/mcp/second-opinion`) | nothing | every tool: `advise`, `ask_model`, `consensus`, `review_diff` |

Discovery (`tools/list`, `ping`) costs nothing and needs no key.

## Getting live prices

- **LLMs** (used by the second-opinion server and by the gateway): call `list_models` on the **account** server. It
  returns USD prices per 1M tokens for input, output, cache read and cache write, per model. Prices are the developers'
  list prices.
- **Images, video and speech:** call `list_models` on the **media** server. It returns current per-unit USD prices
  (per image, per clip or per second of video, per block of transcript characters for speech) with the resolutions,
  durations and constraints each price applies to.
- **Before a specific request:** `simulate_route` on the account server estimates a model request at catalog prices
  and checks the balance and limits, without calling a model.

## How LLM calls are charged (second opinion)

- Each tool call runs one or more model calls (for example, `consensus` asks 2–3 models and then writes a synthesis).
  Every model call is charged by its actual token usage at the model's list price.
- `max_usd` caps the whole tool call (default $0.50, at most $10). The call stops with an error instead of exceeding
  it; long answers may be cut, and the result says so.
- The result shows the cost of every step, the total and the request ID. `get_usage` and `explain_bill` on the
  account server show the same request later.
- If a model call fails, only the model calls that completed are billed.

## How media is charged

- The price of a generation is known before it starts: `list_models` lists it, and video jobs, video edits and image
  batches (`number_of_images > 1`) return an exact quote and charge nothing until you repeat the call with
  `confirm_cost`.
- When a job starts, its quoted price is held on the balance. When it completes, the price is charged and the hold is
  closed. If the price would exceed the amount you confirmed, the call is refused with `PRICE_CHANGED` before
  anything is held.
- **Failed generations are not charged.** If a job fails, times out or is refused by a content filter, the hold is
  released. In a batch, only the finished images are charged.
- `generate_speech` is charged only after valid audio is returned.
- With `wan-3.0`, input video seconds (`reference_videos`, `edit_video` sources) are billed like output seconds;
  input voice samples (`reference_audios`) are not billed.
- `idempotency_key` makes retries safe: a repeated call with the same key never charges twice.

## Topping up

Open the billing page of the web account, or ask the agent to call `top_up` on the account server for the link:
[tokenomat.ai/profile/billing](https://tokenomat.ai/profile/billing?utm_source=github&utm_medium=mcp_readme).

- **PayPal:** pay from a PayPal account or with a card in PayPal's checkout. Card details are entered at PayPal.
- **Crypto:** USDT and USDC stablecoins. The billing page shows the supported networks and the minimum for each.

Top-ups are one-off payments; nothing is charged automatically later.

## Limits on spending

Optional limits, set in the web account:

- per key or OAuth connection: lifetime budget, daily cap (UTC day) and allowed models;
- per project: a shared budget and daily cap for a group of keys.

A request that would exceed a limit is refused before anything is charged. A new OAuth connection has no budget or
daily cap until you set one. See [authentication.md](./authentication.md#limits-on-spending).

## Refunds of the balance

Unused paid balance can be refunded on request within 14 days of the payment, to the same payment method. Bonus
credit is not refundable; paid balance does not expire. The full rules are in the
[refund policy](https://tokenomat.ai/refunds?utm_source=github&utm_medium=mcp_readme).
