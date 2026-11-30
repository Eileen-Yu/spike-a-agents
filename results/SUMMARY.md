# Spike A — results ([CAP-2783](https://linear.app/diagrid/issue/CAP-2783))

_Updated 2026-11-30 14:55 PST. Regenerated after every cell by `results/build-v3-summary.py` — don't edit by hand._

**Current run = v4** (2026-11-30): the v3 prompt, org (`eileen-plus-test`/`default`), samples and grading, re-run on plugin 0.12.2 to check the Spike A fixes. Claude = claude-opus-5-5. Full report: [`plugin-quality-v4/REPORT.md`](plugin-quality-v4/REPORT.md).

- **Claude: all `Agent`** (v3: 14/22 `Agent`). The CAP-2876 fix works for Claude.
- **Codex: both still `App`.** It follows `diagrid-develop` and never reaches the connect path in `diagrid-deploy`. The fix is in review in diagrid-ai#99.
- **Cost per correct result** (`Agent`, through Catalyst): **29% fewer tokens** (3.22M → 2.28M) and **37% less time** (4m53s → 3m04s). [Details](plugin-quality-v4/REPORT.md#cost-v3-vs-v4-claude).
- 8 instruction gaps left (proof step hides the answer 20/23, Agent endpoint unexplained 12/23, readiness 12/23, ...). Fixes are in review in diagrid-ai#99.

**Score (cells ok, latest attempt): claude 21/21 · codex 2/2 · copilot 0/2 (2 pending)** · landed on App instead of Agent: 2 runs · rule violations: 0 · localhost proofs: 0

## Each cell — result · resource kind · tokens in · time

| Framework | Claude | Codex | Copilot |
|---|---|---|---|
| LangGraph | #1 ok · Agent · 1.9M · 2m11s<br>#2 ok · Agent · 1.9M · 2m11s<br>#3 ok · Agent · 2.0M · 2m11s | ok · **App** · 116k · 5m26s | _pending 1_ |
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
| BYOA | ok · Agent · 2.0M · 2m30s | ok · **App** · 126k · 7m37s | _pending 1_ |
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
| codex | 2 | 2 | 121k | 6m 31s | 242k | 13m 03s |

## Findings from v3 (7 tickets)

Found in the v3 run; the counts below are v3's. What v4 still saw is in [`plugin-quality-v4/REPORT.md`](plugin-quality-v4/REPORT.md#what-the-instructions-still-get-wrong).

1. **Skills have no first-class "connect an existing agent" path**: App vs Agent contradicts (landed on App: Claude 8/21, Codex 2/2, Copilot 1/2), skills never say Catalyst doesn't host your code, no documented way to prove a run, name checks mislead — [CAP-2876](https://linear.app/diagrid/issue/CAP-2876) (Urgent)
2. **Tunnel return path times out at ~10s → HTTP 502** on slow agent turns; Agent kind has no timeout setting. Reproduced on prod: calls >10s fail and the CLI retry runs the agent 2–3× — [CAP-2931](https://linear.app/diagrid/issue/CAP-2931)
3. **Credentials in transcripts**: agent printed `~/.diagrid/creds`; `get_connection` returns tokens into chat — [CAP-2926](https://linear.app/diagrid/issue/CAP-2926)
4. **Invisible quotas**: pub/sub 10-topic cap (Dapr Agents crashed on leftover topics, ok on a clean project) and identity cap — [CAP-2932](https://linear.app/diagrid/issue/CAP-2932)
5. **MCP vs CLI on different env/org**, no CLI fallback, `DIAGRID_MCP_URL` undocumented — [CAP-2921](https://linear.app/diagrid/issue/CAP-2921)
6. **MCP/CLI behaviour misleads**: readiness, silent side effects, list filters, dry run, console URL — [CAP-2929](https://linear.app/diagrid/issue/CAP-2929)
7. **Cost**: ~1.9M tokens / ~3 min per connect (≈ week-1 baseline); Copilot 4–8 min — [CAP-2541](https://linear.app/diagrid/issue/CAP-2541)

Evidence counts per finding: [`plugin-quality-v3/FINDINGS.md`](plugin-quality-v3/FINDINGS.md).

## Who fixes what

| Ticket | Skill / plugin (this project) | Other teams |
|---|---|---|
| [CAP-2876](https://linear.app/diagrid/issue/CAP-2876) connect-an-existing-agent path | **Nearly all of it**: App vs Agent, where the code runs, proof recipe, name and project checks | MCP `invoke` tool (MCP server, follow-up) |
| [CAP-2926](https://linear.app/diagrid/issue/CAP-2926) credentials in chat | "Never read `~/.diagrid/*`" rule, optional hook | `get_connection` returns the token inline (MCP server); base64 creds file (CLI) |
| [CAP-2932](https://linear.app/diagrid/issue/CAP-2932) invisible quotas | Check usage first; say what to do at a cap; Dapr Agents hint | Topic cap missing from `get_usage`; unused topics never cleaned up (platform) |
| [CAP-2921](https://linear.app/diagrid/issue/CAP-2921) MCP vs CLI env mismatch | Compare whoami, CLI fallback, document `DIAGRID_MCP_URL` | `invalid_client` error message (auth server) |
| [CAP-2931](https://linear.app/diagrid/issue/CAP-2931) tunnel ~10s timeout | Troubleshooting note only | **Nearly all**: tunnel proxy timeout, Agent timeout field (platform); `diagrid call invoke` ~10s timeout + retries (CLI). Reproduced on prod |
| [CAP-2929](https://linear.app/diagrid/issue/CAP-2929) MCP/CLI behaviour | Work around only | **Nearly all**: readiness, side effects, filters, dry run, exit code, console URL (MCP / CLI / API) |
| [CAP-2920](https://linear.app/diagrid/issue/CAP-2920) example READMEs | — | **All**: `python-ai`, `rust-ai`, `catalyst-quickstarts` READMEs |

In short, the main fix ([CAP-2876](https://linear.app/diagrid/issue/CAP-2876)) is entirely in the skills, and it's also what makes a connect slow.

## Coverage (separate from the quality score, NOT run to the v3 standard)

Run before v3 (2026-11-19 15:35–16:32 PT), Claude only, one run each, MCP not signed in (0 MCP calls), graded by the model's own RESULT. They answer "does the README work", not "how good is the plugin".

- **Quickstarts rerun to the v3 standard** (Claude, MCP on, harness-graded): **15/15 ok** — [`coverage/quickstarts-v3/SCORECARD.md`](coverage/quickstarts-v3/SCORECARD.md)

- Official quickstarts `agents/*` (README happy path, staging Plus): **15/15 ok**. Their leftover topics later filled the pub/sub cap ([CAP-2932](https://linear.app/diagrid/issue/CAP-2932))
- Crash recovery (LangGraph, CrewAI, Mastra): **3/3** crash + resume
- `*-ai/examples` sample (mostly local `dapr run`): Mastra, Eino, Goose ok; python-ai LangGraph needs Dapr ≥ 1.18 ([CAP-2920](https://linear.app/diagrid/issue/CAP-2920))

Ledgers: [`coverage/`](coverage/) · details in [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md#official-quickstarts-coverage-plus).

## Earlier runs (superseded, not a quality score)

Week-1 57/57 and v1/v2 used prompts with CLI recipes; v1/v2 also ran with MCP not signed in (0 MCP calls, ~0.4–0.8M tokens/cell). Their token numbers are **not comparable** to v3 (different prompt and task, not just MCP). They still show one real scenario: with MCP unavailable an agent can finish via the CLI, but no skill tells it how ([CAP-2921](https://linear.app/diagrid/issue/CAP-2921)). Kept for history only: [`archive/SUMMARY-pre-v3.md`](archive/SUMMARY-pre-v3.md).
