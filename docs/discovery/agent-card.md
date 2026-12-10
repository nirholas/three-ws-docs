# The agent card

`https://three.ws/.well-known/agent-card.json` is an Agent-to-Agent (A2A) card. It tells another agent who three.ws is, what skills it exposes, how to authenticate, and how to pay.

```bash
curl -s https://three.ws/.well-known/agent-card.json
```

## What is in it

| Field | Meaning |
|---|---|
| `name`, `description`, `url`, `provider` | Who runs the service |
| `version` | Card version |
| `capabilities` | `streaming: true`, `pushNotifications: false`, `stateTransitionHistory: false`, plus `extensions` |
| `capabilities.extensions` | The x402 payment extension (`https://github.com/google-a2a/a2a-x402/v0.1`). It is optional (`required: false`): activate it to call the pay-per-call skills. Free skills never need it |
| `defaultInputModes`, `defaultOutputModes` | `text/plain` and `application/json` |
| `securitySchemes`, `security` | Optional `bearer` (API key or OAuth token), `apiKey` (`X-API-Key` header) and `oauth2` (authorization code with PKCE, scope `avatars:read`). Anonymous calls work and are rate limited per IP |
| `skills[]` | Each skill: `id`, `name`, `description`, `tags`, `examples`, `inputModes`, `outputModes` |

## Skills it advertises

The card (version 1.5.2 on 2026-12-10, `url` `https://three.ws/api/agents/a2a-paid`) lists five skills: `generate-3d-model`, `validate-model`, `search-avatars`, `inspect-glb-a2a` and `x402-service-catalog`. `inspect-glb-a2a` is the pay-per-call glTF inspector (the x402 extension is activated with the `A2A-Extensions` header). `x402-service-catalog` describes the 97 paid services (market data, 3D, agent infrastructure, live data, launch, trust, payments) listed in the [x402 catalog](x402-catalog.md). `generate-3d-model` is free with a three.ws account, and `validate-model` and `search-avatars` work anonymously (10 results, or 50 with an API key). Read the live card for the current list.

## How a paid call works

The card's own `extensions` entry describes the flow: activate the x402 extension with the `A2A-Extensions` header, and the first call to a pay-per-call skill returns the payment requirements; the retry with a signed payment payload settles and runs it.

1. Send a JSON-RPC `message/send` to the card's `url` (`https://three.ws/api/agents/a2a-paid`).
2. If the skill is a paid one, read the payment requirements it returns: recipient, amount, token and chain.
3. Pay only after you have confirmed those. Retry with a signed payment payload. It settles on-chain and returns the result as a task artifact.

A `message/send` with a plain text message and no payment returns a JSON-RPC task, for example a `failed` task with the reason when the model URL cannot be fetched.

See [The x402 catalog](x402-catalog.md) for choosing a service, and [Tutorials](../tutorials/README.md) for paying one end to end.
