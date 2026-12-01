# Spike A — results ([CAP-2783](https://linear.app/diagrid/issue/CAP-2783))

_Updated 2026-12-01 15:16 PST. Regenerated after every cell by `results/build-v3-summary.py` — don't edit by hand._

**Current run = v4** (2026-11-30): the v3 prompt, org (`eileen-plus-test`/`default`), samples and grading, re-run on plugin 0.12.2 to check the Spike A fixes. Claude = claude-opus-5-5. Full report: [`plugin-quality-v4/REPORT.md`](plugin-quality-v4/REPORT.md).

- **Claude and Copilot: all `Agent`** (v3: Claude 14/22, Copilot 1/2). The CAP-2876 fix works for both. Copilot CLI 1.0.114.
- **Codex: BYOA `Agent`, LangGraph still `App`** (12-01 re-run). LangGraph follows `diagrid-agent-scaffold` and `diagrid-develop` and never reaches the connect path in `diagrid-deploy`. Fixed by diagrid-ai#98 and #99, both in review.
- **Cost per correct result** (`Agent`, through Catalyst): **29% fewer tokens** (3.22M → 2.28M) and **37% less time** (4m53s → 3m04s). [Details](plugin-quality-v4/REPORT.md#cost-v3-vs-v4-claude).
- 8 instruction gaps left (proof step hides the answer 20/23, Agent endpoint unexplained 12/23, readiness 12/23, ...). Fixes are in review in diagrid-ai#99.

**Score (cells ok, latest attempt): claude 21/21 · codex 2/2 · copilot 2/2** · landed on App instead of Agent: 3 runs · rule violations: 0 · localhost proofs: 0

## Each cell — result · resource kind · tokens in · time

| Framework | Claude | Codex | Copilot |
|---|---|---|---|
| LangGraph | #1 ok · Agent · 1.9M · 2m11s<br>#2 ok · Agent · 1.9M · 2m11s<br>#3 ok · Agent · 2.0M · 2m11s | #1 ok · **App** · 116k · 5m26s<br>#2 ok · **App** · 99k · 4m34s | ok · Agent · 2.0M · 3m24s |
| LangChain | ok · Agent · 1.9M · 2m55s |  |  |
| CrewAI | ok · Agent · 1.8M · 2m20s |  |  |
| Google ADK | ok · Agent · 1.6M · 2m45s |  |  |
| Strands | ok · Agent · 2.1M · 2m15s |  |  |
| Pydantic AI | ok · Agent · 2.2M · 2m20s |  |  |
| OpenAI Agents | ok · Agent · 2.0M · 2m30s |  |  |
| Claude Agent SDK | ok · Agent · 2.7M · 3m45s |  |  |
| smolagents | ok · Agent · 1.9M · 2m30s |  |  |
| Deep Agents | ok · Agent · 2.1M · 4m31s |  |  |
| HolmesGPT | ok · Agent · 4.4M · 4m16s |  |  |
| Dapr Agents | ok · Agent · 5.4M · 5m51s |  |  |
| BYOA | ok · Agent · 2.0M · 2m30s | #1 ok · **App** · 126k · 7m37s<br>#2 ok · Agent · 78k · 4m41s | ok · Agent · 1.1M · 2m45s |
| .NET MAF | ok · Agent · 1.6M · 2m30s |  |  |
| Spring AI | ok · Agent · 1.8M · 4m41s |  |  |
| LangChainGo | ok · Agent · 2.3M · 4m11s |  |  |
| Eino | ok · Agent · 1.9M · 2m11s |  |  |
| Mastra | ok · Agent · 2.1M · 2m37s |  |  |
| Goose | ok · Agent · 2.3M · 3m06s |  |  |

Tokens in = everything the model read (incl. cache). Time = harness clock per cell. Full per-run detail: [`plugin-quality-v4/SCORECARD.md`](plugin-quality-v4/SCORECARD.md). v3 baseline: [`plugin-quality-v3/SCORECARD.md`](plugin-quality-v3/SCORECARD.md).

## Cost

| Client | cells | ok | avg tokens in | avg time | total tokens in | total time |
|---|---:|---:|---:|---:|---:|---:|
| claude | 21 | 21 | 2.3M | 3m 03s | 47.9M | 64m 17s |
| codex | 4 | 4 | 105k | 5m 34s | 419k | 22m 18s |
| copilot | 2 | 2 | 1.6M | 3m 04s | 3.1M | 6m 09s |

## Still open (2026-11-30)

Everything else from v3 is fixed. v3 findings with evidence counts: [`plugin-quality-v3/FINDINGS.md`](plugin-quality-v3/FINDINGS.md).

| What | Ticket | Fix |
|---|---|---|
| Codex LangGraph still creates an `App`, not an `Agent` | [CAP-2876](https://linear.app/diagrid/issue/CAP-2876) | [diagrid-ai#98](https://github.com/diagridio/diagrid-ai/pull/98) and [#99](https://github.com/diagridio/diagrid-ai/pull/99), in review |
| `diagrid call invoke -v` prints a live token (7/23) | [CAP-2926](https://linear.app/diagrid/issue/CAP-2926) | [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99), in review |
| Skill describes the `diagrid_get_usage` response wrongly (8/23) | [CAP-2932](https://linear.app/diagrid/issue/CAP-2932) | [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99), in review |
| Readiness and delete work differently from what the skills say (12/23, 7/23) | [CAP-2929](https://linear.app/diagrid/issue/CAP-2929) | [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99), in review |
| Per-run cost not cut yet (2.28M tokens on average) | [CAP-2541](https://linear.app/diagrid/issue/CAP-2541) | Backlog. [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99) removes the readiness polling and proof-step searching |
| MCP and CLI can point at different environments | [CAP-2921](https://linear.app/diagrid/issue/CAP-2921) | Fixes merged, waiting on validation |

## Coverage (separate from the quality score, NOT run to the v3 standard)

Run before v3 (2026-11-19 15:35–16:32 PT), Claude only, one run each, MCP not signed in (0 MCP calls), graded by the model's own RESULT. They answer "does the README work", not "how good is the plugin".

- **Quickstarts rerun to the v3 standard** (Claude, MCP on, harness-graded): **15/15 ok** — [`coverage/quickstarts-v3/SCORECARD.md`](coverage/quickstarts-v3/SCORECARD.md)

- Official quickstarts `agents/*` (README happy path, staging Plus): **15/15 ok**. Their leftover topics later filled the pub/sub cap ([CAP-2932](https://linear.app/diagrid/issue/CAP-2932))
- Crash recovery (LangGraph, CrewAI, Mastra): **3/3** crash + resume
- `*-ai/examples` sample (mostly local `dapr run`): Mastra, Eino, Goose ok; python-ai LangGraph needs Dapr ≥ 1.18 ([CAP-2920](https://linear.app/diagrid/issue/CAP-2920))

Ledgers: [`coverage/`](coverage/) · details in [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md#official-quickstarts-coverage-plus).

## Earlier runs (superseded, not a quality score)

Week-1 57/57 and v1/v2 used prompts with CLI recipes; v1/v2 also ran with MCP not signed in (0 MCP calls, ~0.4–0.8M tokens/cell). Their token numbers are **not comparable** to v3 (different prompt and task, not just MCP). They still show one real scenario: with MCP unavailable an agent can finish via the CLI, but no skill tells it how ([CAP-2921](https://linear.app/diagrid/issue/CAP-2921)). Kept for history only: [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md).
