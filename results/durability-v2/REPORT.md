# Durability test (CAP-2786), 2026-11-30 to 12-01

I asked each client to make the Spike A sample agent durable on Diagrid, then to prove it:
kill the agent process in the middle of a request, restart it, and show the same run finishing
with "shipped". The prompt is the `text-durable` block in
[`../spike-prompt.md`](../spike-prompt.md#durability-prompt-cap-2786).

The plugin was the CAP-2550 branch, diagrid-ai#98 at `ba053f8`: Claude loaded it with
`--plugin-dir`, and Codex and Copilot got its `skills/` folder. Org `eileen-plus-test`,
project `default`, staging.

The harness grades each run, not the model:

- the durability skill loaded;
- the diff adds a durable wrapper (an adapter runner, or a loop on Dapr Workflows);
- no auth or identity code was added;
- the run id the model reports is `COMPLETED` in `diagrid workflow list`.

## Result

| Client | Passed | Notes |
|---|---|---|
| **Claude** | **21/21** | Every framework. Median 3.3M tokens in, 4m18s |
| Copilot | **2/2** | BYOA passed first time. LangGraph passed on the re-run with `f4cbcc4`, see below |
| Codex | **2/2** | Re-run on 12-01 with `c01beed` (#98 rebased on #99), after the user-level skills were updated. See below |

Each passing run says in its RESULT how it knew the run resumed. In the ones I read
(LangGraph and BYOA), the run's history has one `ExecutionStarted`, and the steps that finished
before the kill did not run again.

**Codex needed a third try.** Codex also loads user-level skills from `~/.agents/skills`,
and that copy on this machine still had the old `diagrid-agent-scaffold` and
`diagrid-agent-harness` skills. The first attempts hung with no output (`fail-noresult`), and
the second mixed the old skills in (`not-run`). For the third I set the user-level copy to the
#98 build: LangGraph and BYOA both passed (0.27M and 0.14M tokens, 10m51s and 6m05s).

## What the runs found in #98, now fixed

The pilot runs found these, and `ba053f8` fixed them before this run:

- `adapters.md` named `runner.run_sync()` for LangGraph and Deep Agents, which only have
  `invoke()`.
- Nothing said how to keep the app's own HTTP route instead of `serve()`, which replaces it
  with `/agent/run` on port 5001.
- Nothing said when an `Agent` needs `spec.endpoint`. A worker that only dials out leaves it out.
- The BYOA Python file covered only Anthropic. It now maps OpenAI Chat Completions.
- The BYOA kill test asked for a new slow tool, against a user who asked to keep their tools.

## Every run

| Framework | Client | Status | Wrapper | Crash test | Run on Diagrid | Tokens in | Time |
|---|---|---|---|---|---|---:|---:|
| LangGraph | claude #1 | ok | yes | ok | COMPLETED | 3.0M | 5m29s |
| LangGraph | claude #2 | ok | yes | ok | COMPLETED | 4.3M | 7m10s |
| LangGraph | claude #3 | ok | yes | ok | COMPLETED | 3.0M | 4m18s |
| LangChain | claude | ok | yes | ok | COMPLETED | 2.9M | 3m55s |
| CrewAI | claude | ok | yes | ok | COMPLETED | 2.8M | 4m13s |
| Google ADK | claude | ok | yes | ok | COMPLETED | 3.4M | 8m36s |
| Strands | claude | ok | yes | ok | COMPLETED | 2.1M | 3m19s |
| Pydantic AI | claude | ok | yes | ok | COMPLETED | 3.3M | 4m24s |
| OpenAI Agents | claude | ok | yes | ok | COMPLETED | 4.3M | 3m34s |
| Claude Agent SDK | claude | ok | yes | ok | COMPLETED | 2.1M | 3m39s |
| smolagents | claude | ok | yes | ok | COMPLETED | 2.7M | 3m34s |
| Deep Agents | claude | ok | yes | ok | COMPLETED | 3.1M | 3m44s |
| HolmesGPT | claude | ok | yes | ok | COMPLETED | 5.5M | 8m46s |
| Dapr Agents | claude | ok | already durable | ok | COMPLETED | 4.0M | 7m25s |
| BYOA | claude | ok | yes | ok | COMPLETED | 3.0M | 3m13s |
| .NET MAF | claude | ok | yes | ok | COMPLETED | 5.8M | 4m54s |
| Spring AI | claude | ok | yes | ok | COMPLETED | 3.5M | 4m05s |
| LangChainGo | claude | ok | yes | ok | COMPLETED | 3.0M | 6m19s |
| Eino | claude | ok | yes | ok | COMPLETED | 4.9M | 8m20s |
| Mastra | claude | ok | yes | ok | COMPLETED | 3.6M | 3m59s |
| Goose | claude | ok | yes | ok | COMPLETED | 4.3M | 38m04s* |
| LangGraph | copilot #1 | fail-crash | yes | self-graded fail | COMPLETED | 11.1M | 28m37s |
| LangGraph | copilot #2 (`f4cbcc4`) | ok | yes | ok | COMPLETED | 5.1M | 11m33s |
| BYOA | copilot | ok | yes | ok | COMPLETED | 4.9M | 6m04s |

\* The laptop slept during this cell; its time is wall clock.

The pilot (`../durability-v1/`) ran before the fixes, on LangGraph and BYOA only. Its first four
cells are `not-run`: the plugin's MCP sign-in did not carry over to `--plugin-dir`.

**Copilot's LangGraph run needed a skill fix.** On the first try it resumed the run, then
confirmed "shipped" on a fresh run instead of the resumed one, and graded itself a fail.
`f4cbcc4` says the proof is the answer of the run that was killed. On the re-run Copilot read
that run's answer, and Diagrid shows the run `COMPLETED`. The harness missed the RESULT's
format, so I graded this row by hand.

## Next

- Merge diagrid-ai#98, then update `~/.agents/skills` from main.
