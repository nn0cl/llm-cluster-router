# Feature: xAI Grok Responses Provider

## Goal

Allow callers to route task packages to xAI Grok through configuration while
preserving the existing task-package, output-path, metadata, retry, and
no-fallback contracts.

## EARS

When a configured host has `provider: "xai"`, the manager shall send the
normalized generation request to the xAI Responses API at `/v1/responses` using
Bearer authentication from `api_key_env` (default `XAI_API_KEY`).

When the host omits `url`, the manager shall default the base URL to
`https://api.x.ai`.

When xAI returns usage with `input_tokens_details.cached_tokens`, the manager
shall report those values in the common `prompt_cache` metadata shape without
exposing credentials or full prompt content.

When the selected `xai` provider fails after its retry budget, the manager shall
fail with that provider's classified error and shall not call another provider
or mock.

When a task package is routed to an existing provider, existing request and
metadata behavior for that provider shall remain unchanged.

## Proposed Config Contract

```json
{
  "label": "xai-grok-api",
  "provider": "xai",
  "url": "https://api.x.ai",
  "api_key_env": "XAI_API_KEY",
  "models": ["grok-4.5"]
}
```

Sample model names are configuration examples, not production mandates.

## Out of Scope

- Chat Completions-only transport (`/v1/chat/completions`) as a separate adapter
- Live search, tools, or agentic xAI features
- Changing `default_profile` away from `easy`
- SDK dependencies for xAI
