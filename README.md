# Hyperscale SDK for Node.js

Official JavaScript/TypeScript client for the Hyperscale inference platform. Use it to run chat completions, list models, inspect model endpoints, check usage and credits, and stream responses in Node.js **18+**.

---

## Installation

```bash
npm install @hyperscale-sdk/sdk
```

## Setup

### API key

1. Obtain an API key from Hyperscale (dashboard or account tools).
2. Pass it when constructing the client, or read it from the environment in your app.

```javascript
import { HyperscaleClient } from "@hyperscale-sdk/sdk";

const client = new HyperscaleClient({
  apiKey: process.env.HYPERSCALE_API_KEY,
});
```

Never commit real keys. Use environment variables or a secrets manager.

### Client options

| Option | Type | Description |
|--------|------|-------------|
| `apiKey` | `string` | **Required.** Your Hyperscale API key. |
| `fetch` | `typeof fetch` | Optional. Custom `fetch` implementation (testing, older runtimes, proxies). |
| `maxRetries` | `number` | Optional. Maximum retries for transient failures (default: `3`). |
| `retryBaseDelayMs` | `number` | Optional. Base delay in milliseconds for backoff (default: `500`). |

TypeScript users can import `HyperscaleClientOptions` for full typing.

---

## Quick start

```javascript
import { HyperscaleClient } from "@hyperscale-sdk/sdk";

const client = new HyperscaleClient({ apiKey: process.env.HYPERSCALE_API_KEY });

const completion = await client.chat.completions.create({
  model: "provider/model-name",
  messages: [{ role: "user", content: "Hello!" }],
  max_tokens: 256,
});

const text = completion.choices[0]?.message?.content;
console.log(text);
console.log(completion.usage);
```

Always set `max_tokens` (or follow your model’s documented limits) so requests stay predictable.

---

## Chat completions

### Non-streaming

`client.chat.completions.create` sends a chat request and returns a full response object when `stream` is omitted or `false`.

```javascript
const response = await client.chat.completions.create({
  model: "provider/model-name",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "Summarize this in one sentence." },
  ],
  max_tokens: 128,
  temperature: 0.7,
});
```

Common request fields (all optional unless noted):

- `model` (required) — Model identifier, usually `author/slug` form.
- `messages` (required) — Array of `{ role, content, ... }` messages. `content` may be a string or structured parts for multimodal inputs.
- `max_tokens` — Strongly recommended cap on generated tokens.
- `stream` — Set to `true` for streaming (see below).
- `temperature`, `top_p`, `top_k`, penalties, `stop`, `seed`, `tools`, `tool_choice`, `response_format`, and other fields as supported by the platform.

Optional second argument: `{ signal: AbortSignal }` to cancel the request.

### Streaming

With `stream: true`, the method returns an async iterable of chunks. Aggregate `delta.content` from each chunk to build the assistant reply.

```javascript
const stream = await client.chat.completions.create({
  model: "provider/model-name",
  messages: [{ role: "user", content: "Say hello briefly." }],
  stream: true,
  max_tokens: 64,
});

let full = "";
for await (const chunk of stream) {
  full += chunk.choices[0]?.delta?.content ?? "";
}
console.log(full);
```

---

## Models

### List models

```javascript
const models = await client.models.list();
console.log(models.map((m) => m.id));
```

Each entry includes fields such as `id`, `name`, `context_length`, `pricing`, and optional architecture metadata. The SDK may cache list results for a short period to reduce load.

### Filter by category

```javascript
const chatModels = await client.models.list({ category: "chat" });
```

Matching uses each model’s `type` or `category` field when present.

### Model endpoints (providers)

For a given model, you can list available endpoints (provider routes) using the **author** and **slug** segments from the model id. For example, if the model id is `anthropic/claude-3-5-sonnet`, use `author = "anthropic"` and `slug = "claude-3-5-sonnet"`.

```javascript
const endpoints = await client.models.endpoints("anthropic", "claude-3-5-sonnet");
```

---

## Other operations

### Generation details

After a chat completion, you can load extra stats (tokens, cost-related fields, etc.) using the completion `id`:

```javascript
const completion = await client.chat.completions.create({ /* ... */ });
const stats = await client.generations.get(completion.id);
```

Underlying request pattern: `GET` with query parameter `id`.

### Key and credits

```javascript
const keyInfo = await client.keys.getKeyInfo();
const credits = await client.keys.getCredits();
```

Use these for dashboards, balance checks, or rate-limit awareness.

Some deployments may expose optional key management helpers on `client.keys`; availability depends on your Hyperscale configuration.

## Errors

The SDK throws typed errors extending `HyperscaleError`, including:

- `ValidationError` — Invalid parameters (e.g. HTTP 400).
- `AuthError` — Authentication or key problems (e.g. HTTP 401).
- `InsufficientCreditsError` — Billing/credits (e.g. HTTP 402).
- `RateLimitError` — Too many requests (e.g. HTTP 429).
- `UpstreamError` — Gateway or service issues (e.g. HTTP 502/503).

Errors expose `message`, and often `status`, `code`, and `body` for debugging.

```javascript
import { AuthError, RateLimitError } from "@hyperscale-sdk/sdk";

try {
  await client.chat.completions.create({ /* ... */ });
} catch (e) {
  if (e instanceof AuthError) {
    /* refresh or fix API key */
  } else if (e instanceof RateLimitError) {
    /* backoff and retry */
  }
  throw e;
}
```

Streaming may surface `StreamError` for mid-stream failures; streaming requests are not retried automatically the same way as single JSON responses.

---

## Exports (overview)

- **Client:** `HyperscaleClient`, `HyperscaleClientOptions`
- **Resources:** `ChatResource`, `ModelsResource`, `GenerationsResource`, `KeysResource`
- **Errors:** `HyperscaleError`, `ValidationError`, `AuthError`, `InsufficientCreditsError`, `RateLimitError`, `UpstreamError`, `StreamError`, plus helpers like `errorFromResponse`, `withRetry`
- **Streaming helpers:** `parseSSEStream`, `isStreamErrorPayload`
- **Types:** chat, model, usage, and response types (see `dist/index.d.ts` or source `types.ts`)

---

## Requirements

- **Node.js** 18 or newer (native `fetch` is used unless you pass a custom `fetch`).

---

## License

MIT (see package metadata).
