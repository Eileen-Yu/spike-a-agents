# Spike A before and after (CAP-2786), 2026-12-01

**Before** is v3 (2026-11-19, plugin 0.10.x), the baseline. **After** is v5 (2026-12-01): the
plugin built from diagrid-ai#98 at `c01beed`, which includes everything merged up to #99. v4
(2026-11-30, plugin 0.12.2) is the step in between.

All three runs used the same prompt ([`spike-prompt.md`](spike-prompt.md)), samples, staging
org (`eileen-plus-test`, project `default`) and grading. Codex and Copilot got the same skills
as Claude. Copilot ran on CLI 1.0.114.

## Connect an existing agent

| | Before (v3) | v4 | After (v5) |
|---|---:|---:|---:|
| **Claude**: request answered through Catalyst | 22/23 | 21/21 | **21/21** |
| **Claude**: created an `Agent`, not an `App` | 14/23 | 21/21 | **21/21** |
| Claude tokens in per run, median | 1.82M | 2.03M | **1.54M** (−15%) |
| Claude tokens in per run, average | 1.96M | 2.28M | **1.69M** (−14%) |
| Claude time per run, median | 2m51s | 2m30s | **2m13s** (−22%) |
| Claude tool calls per run, average | 28.0 | 31.9 | **26.9** |
| Claude MCP calls per run, average | 13.3 | 15.1 | **12.8** |
| Claude tokens in per correct result | 3.22M | 2.28M | **1.69M** (−48%) |
| Claude time per correct result | 4m53s | 3m04s | **2m38s** (−46%) |
| **Codex**: created an `Agent` | 0/2 | 1/2 | **2/2** |
| **Copilot**: created an `Agent` | 1/2 | 2/2 | **2/2** |

v4's Codex row is its 12-01 re-run. Its 11-30 runs read an older user-level skill copy from
`~/.agents/skills` and don't count.

Eight of the 21 Claude runs in v5 found an `Agent` left in the project by an earlier run and
reused it instead of creating one (marked * below), which is cheaper. Without those eight, the
v5 median is still 1.54M tokens in and 2m11s.

### Per framework (Claude)

| Framework | Before kind | After kind | Before tokens in | v4 | After tokens in |
|---|---|---|---:|---:|---:|
| LangGraph (×3, median) | Agent | Agent | 1.89M | 1.89M | 1.45M* |
| LangChain | Agent | Agent | 2.48M | 1.88M | 1.65M* |
| CrewAI | **App** | Agent | 1.59M | 1.81M | 1.72M* |
| Google ADK | Agent | Agent | 1.57M | 1.57M | 1.75M |
| Strands | Agent | Agent | 1.68M | 2.10M | 1.42M* |
| Pydantic AI | **App** | Agent | 2.11M | 2.25M | 1.35M |
| OpenAI Agents | **App** | Agent | 1.45M | 2.03M | 1.44M |
| Claude Agent SDK | Agent | Agent | 2.54M | 2.73M | 1.97M* |
| smolagents | **App** | Agent | 1.79M | 1.86M | 1.97M |
| Deep Agents | Agent | Agent | 1.62M | 2.06M | 1.75M |
| HolmesGPT | **App** | Agent | 2.01M | 4.43M | 1.23M |
| Dapr Agents | Agent | Agent | 3.29M | 5.39M | 2.68M |
| BYOA | Agent | Agent | 1.60M | 2.03M | 1.46M* |
| .NET MAF | Agent | Agent | 1.83M | 1.60M | 1.32M |
| Spring AI | Agent | Agent | 2.03M | 1.84M | 1.54M |
| LangChainGo | **App** | Agent | 1.66M | 2.29M | 2.49M |
| Eino | Agent | Agent | 1.88M | 1.91M | 1.66M |
| Mastra | **App** | Agent | 1.59M | 2.08M | 1.53M |
| Goose | **App** | Agent | 1.59M | 2.29M | 2.17M* |

## Make an agent durable (new in week 2, no before)

Make the agent durable, kill it mid-run, restart it, and show the same run finishing. Details:
[`durability-v2/REPORT.md`](durability-v2/REPORT.md).

| | Passed | Tokens in per run, median |
|---|---:|---:|
| Claude | **21/21** | 3.26M |
| Codex | **2/2** | 0.20M (Codex counts differently) |
| Copilot | 1/2 | 4.9M / 11.1M |

Copilot's LangGraph run did resume, and its run is `COMPLETED` on Diagrid, but Copilot never
checked that run's answer and graded itself a fail.

## Still open

- **Copilot doesn't verify the resumed run's answer** in the LangGraph durability test.
- **"App ID" misleads.** In the v5 BYOA connect run, Codex reused an `Agent` but reported it
  as an `App`, because the identity behind an `Agent` is called its App ID.
- **Test hygiene:** earlier runs left seven `Agent` resources in the project. The next run
  should start from a clean project.
