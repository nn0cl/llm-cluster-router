# LISS-0035: xAI Grok provider

## Metadata

- Local issue ID: LISS-0035
- GitHub issue: none
- Status: done
- Phase: phase-2-green
- Type: feature
- Priority: medium
- Owner/agent: AI agent
- Related branch: feature/xai-grok-provider

## Summary

Add first-class `provider: "xai"` support for the xAI Grok Responses API,
including defaults, mocked unit tests, sample config/profile, and docs.

## Acceptance Notes

- Support `provider: "xai"`, default URL `https://api.x.ai`, default key env
  `XAI_API_KEY`.
- Send Responses API requests through the existing replaceable HTTP boundary.
- Map output text and usage/cache fields into the common result contract.
- Preserve no-fallback and bounded retry behavior.
- Do not add an SDK or real-network test dependency.

## Dependencies

- Parent: none
- Depends on: existing provider adapter extraction
- Blocks: none
- Related: `docs/specs/xai-grok-provider.md`, ADR 0008/0009 patterns

## Verification

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests`
- `python3 -m py_compile scripts/ollama_cluster_manager.py scripts/adapters/providers.py`
- `python3 -m json.tool references/ollama_cluster_config.sample.json >/dev/null`
