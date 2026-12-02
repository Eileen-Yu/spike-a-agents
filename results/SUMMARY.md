# Spike A — results ([CAP-2783](https://linear.app/diagrid/issue/CAP-2783))

_Updated 2026-12-01 17:03 PST. Regenerated after every cell by `results/build-v3-summary.py` — don't edit by hand._

**Current run = v5** (2026-12-01): the v3 prompt, org (`eileen-plus-test`/`default`), samples and grading, on the plugin built from [diagrid-ai#98](https://github.com/diagridio/diagrid-ai/pull/98) at `c01beed` (it includes everything merged up to #99). Claude = claude-opus-5-5, Copilot CLI 1.0.114. Before and after, v3 vs v4 vs v5: [`BEFORE-AFTER.md`](BEFORE-AFTER.md).

- **Every client creates an `Agent`**: Claude 21/21 (v3 14/23), Codex 2/2 (v3 0/2), Copilot 2/2 (v3 1/2).
- **Cheaper and faster than the baseline** (Claude): median 1.54M tokens in per run (v3 1.82M, −15%) and 2m13s (v3 2m51s, −22%). Per correct result, 1.69M tokens (v3 3.22M, −48%).
- **Durability works** (new in week 2): Claude 21/21 and Codex 2/2 kill the agent mid-run and the same run finishes. Copilot 1/2. [`durability-v2/REPORT.md`](durability-v2/REPORT.md).
- Codex and Copilot ran 2 cells each, so their results show the direction, not a rate.

**Score (cells ok, latest attempt): claude 21/21 · codex 2/2 · copilot 2/2** · landed on App instead of Agent: 0 runs · rule violations: 0 · localhost proofs: 0

## Each cell — result · resource kind · tokens in · time

| Framework | Claude | Codex | Copilot |
|---|---|---|---|
| LangGraph | #1 ok · Agent · 1.4M · 2m38s<br>#2 ok · Agent · 1.4M · 2m04s<br>#3 ok · Agent · 1.5M · 2m13s | ok · Agent · 84k · 3m39s | ok · Agent · 1.3M · 2m33s |
| LangChain | ok · Agent · 1.7M · 2m08s |  |  |
| CrewAI | ok · Agent · 1.7M · 2m19s |  |  |
| Google ADK | ok · Agent · 1.8M · 2m09s |  |  |
| Strands | ok · Agent · 1.4M · 2m08s |  |  |
| Pydantic AI | ok · Agent · 1.3M · 1m58s |  |  |
| OpenAI Agents | ok · Agent · 1.4M · 2m19s |  |  |
| Claude Agent SDK | ok · Agent · 2.0M · 4m19s |  |  |
| smolagents | ok · Agent · 2.0M · 2m18s |  |  |
| Deep Agents | ok · Agent · 1.7M · 2m13s |  |  |
| HolmesGPT | ok · Agent · 1.2M · 2m30s |  |  |
| Dapr Agents | ok · Agent · 2.7M · 7m56s |  |  |
| BYOA | ok · Agent · 1.5M · 2m09s | ok · Agent · 90k · 4m55s | ok · Agent · 1.2M · 3m44s |
| .NET MAF | ok · Agent · 1.3M · 2m03s |  |  |
| Spring AI | ok · Agent · 1.5M · 2m04s |  |  |
| LangChainGo | ok · Agent · 2.5M · 2m11s |  |  |
| Eino | ok · Agent · 1.7M · 2m06s |  |  |
| Mastra | ok · Agent · 1.5M · 2m54s |  |  |
| Goose | ok · Agent · 2.2M · 2m44s |  |  |

Tokens in = everything the model read (incl. cache). Time = harness clock per cell. Full per-run detail: [`plugin-quality-v5/SCORECARD.md`](plugin-quality-v5/SCORECARD.md). v3 baseline: [`plugin-quality-v3/SCORECARD.md`](plugin-quality-v3/SCORECARD.md).

## Cost

| Client | cells | ok | avg tokens in | avg time | total tokens in | total time |
|---|---:|---:|---:|---:|---:|---:|
| claude | 21 | 21 | 1.7M | 2m 38s | 35.5M | 55m 23s |
| codex | 2 | 2 | 87k | 4m 17s | 174k | 8m 34s |
| copilot | 2 | 2 | 1.2M | 3m 08s | 2.5M | 6m 17s |

## Still open (2026-12-01)

Everything else from v3 and v4 is fixed: in main up to diagrid-ai#99, or in #98. v3 findings with evidence counts: [`plugin-quality-v3/FINDINGS.md`](plugin-quality-v3/FINDINGS.md).

| What | Ticket | Fix |
|---|---|---|
| Copilot confirmed a fresh run's answer instead of the resumed run's (LangGraph durability) | [CAP-2786](https://linear.app/diagrid/issue/CAP-2786) | [diagrid-ai#98](https://github.com/diagridio/diagrid-ai/pull/98) at `f4cbcc4`, re-test running |
| "App ID" misleads: Codex reported a reused `Agent` as an `App` | [CAP-2876](https://linear.app/diagrid/issue/CAP-2876) | Not filed yet |
| Earlier runs left seven `Agent` resources in the project | — | Clean the project before the next run |

## Coverage (separate from the quality score, NOT run to the v3 standard)

Run before v3 (2026-11-19 15:35–16:32 PT), Claude only, one run each, MCP not signed in (0 MCP calls), graded by the model's own RESULT. They answer "does the README work", not "how good is the plugin".

- **Quickstarts rerun to the v3 standard** (Claude, MCP on, harness-graded): **15/15 ok** — [`coverage/quickstarts-v3/SCORECARD.md`](coverage/quickstarts-v3/SCORECARD.md)

- Official quickstarts `agents/*` (README happy path, staging Plus): **15/15 ok**. Their leftover topics later filled the pub/sub cap ([CAP-2932](https://linear.app/diagrid/issue/CAP-2932))
- Crash recovery (LangGraph, CrewAI, Mastra): **3/3** crash + resume
- `*-ai/examples` sample (mostly local `dapr run`): Mastra, Eino, Goose ok; python-ai LangGraph needs Dapr ≥ 1.18 ([CAP-2920](https://linear.app/diagrid/issue/CAP-2920))

Ledgers: [`coverage/`](coverage/) · details in [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md#official-quickstarts-coverage-plus).

## Earlier runs (superseded, not a quality score)

Week-1 57/57 and v1/v2 used prompts with CLI recipes; v1/v2 also ran with MCP not signed in (0 MCP calls, ~0.4–0.8M tokens/cell). Their token numbers are **not comparable** to v3 (different prompt and task, not just MCP). They still show one real scenario: with MCP unavailable an agent can finish via the CLI, but no skill tells it how ([CAP-2921](https://linear.app/diagrid/issue/CAP-2921)). Kept for history only: [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md).
