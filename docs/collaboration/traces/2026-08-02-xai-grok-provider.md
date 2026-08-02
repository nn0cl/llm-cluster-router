# AI Work Trace

## Request

- Date: 2026-08-02
- User request: Execute as a separate PR: xAI Grok router provider.
- Current phase: Feature Path Phase 2 Green (tests + minimal implementation + docs)

## Context Ledger

- Included:
  - Existing openai/sakana provider adapter path
  - xAI public Responses API docs (`https://api.x.ai/v1/responses`, `XAI_API_KEY`)
  - Config normalization, sample config, README/SKILL/catalog
- Omitted:
  - Live xAI network calls
  - Chat Completions-only adapter
  - Pricing tables
- Assumptions:
  - Canonical provider id is `xai` (vendor), models remain `grok-*`
  - OpenAI Responses payload shape is accepted by xAI
  - Sample model `grok-4.5` is illustrative only
- Open decisions:
  - Whether production configs should prefer a different Grok model name

## Routing

- Model/assistant/tool: Grok Build + deterministic unittest
- Reason: local adapter change with mocked HTTP
- Privacy constraints: no real API keys

## Cost / Reasoning Control

- Operating path: Feature Path
- Deterministic checks: unittest, py_compile, json.tool
- Avoided LLM work: no external provider calls in tests

## Referee Decisions

- User authorized separate PR execution for Workstream B after design intake.

## Verification

- Commands/checks: see LISS-0035
- Result: recorded in final PR notes after test run

## Changed Files

- `scripts/adapters/providers.py`
- `scripts/ollama_cluster_manager.py`
- `scripts/mcp_server.py`
- `tests/test_ollama_cluster_router_skill.py`
- `references/ollama_cluster_config.sample.json`
- `references/agent_system_prompt.md`
- `README.md`, `README.ja.md`, `SKILL.md`
- `docs/architecture/model-routing-catalog.md`
- `docs/specs/xai-grok-provider.md`
- `docs/issues/LISS-0035-xai-grok-provider.md`
- This trace

## Next Safe Action

- Referee reviews PR; optional live smoke with `XAI_API_KEY` after merge.

## Notes

- Expected behavior: callers can configure `provider: "xai"` and route tasks to
  Grok without changing the public task-package contract.
