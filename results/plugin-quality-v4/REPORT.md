# Spike A re-run (v4), 2026-11-30

I re-ran the Spike A prompt to check the Spike A fixes. Every one of them is merged in
plugin 0.12.2. Everything else matched v3: the same staging org (`eileen-plus-test`), the
same prompt, the same samples and the same grading. Codex and Copilot got the same skills
from `diagrid-ai` main at `b04d478`.

This run does not test durability or MCP on behalf of the user. The prompt says "don't make
it durable", and the agent-durability skill (CAP-2550) is not merged yet. CAP-2786 still
needs a run with those steps.

## Result

| | v3 (2026-11-19, plugin 0.10.x) | v4 (today, plugin 0.12.2) |
|---|---|---|
| Claude: reached "shipped" through Catalyst | 22/22 | **21/21** |
| Claude: created an `Agent`, not an `App` | 14/22 | **21/21** |
| Codex | 2/2, both `App` | 2/2; LangGraph still `App`, BYOA `Agent` on the 12-01 re-run |
| Copilot | 2/2, LangGraph `App`, BYOA `Agent` | **2/2, both `Agent`** (Copilot CLI 1.0.114) |
| Claude tokens in, median (range) | 1.82M (1.45–3.80M) | 2.03M (1.57–5.39M) |
| Claude wall time, median | 2m51s | 2m30s |
| Claude MCP calls, average | 13.2 | 15.1 |
| User code changed | 0 | 0 |

**The main fix worked for Claude.** "App instead of Agent" (CAP-2876) is gone from Claude
runs: 21/21 created an `Agent`. Each run also proved its request through Catalyst, with the
agent's own log showing the request arrive.

**Codex only half picked up the fix.** Codex also reads user-level skills from
`~/.agents/skills`, and on 11-30 that copy was from 11-18, so both of its runs that day used
old skills and created an `App`. I updated that copy to the same commit and re-ran both on
12-01: BYOA created an `Agent`, and LangGraph still created an `App`. LangGraph read
`diagrid-agent-scaffold` and `diagrid-develop`, which both start from a new app, and never
reached the "connect an agent you already have" path in `diagrid-deploy`. diagrid-ai#98 removes
`diagrid-agent-scaffold`, and diagrid-ai#99 points `diagrid-develop` at that path.

**A correct result is much cheaper.** See the cost section below.

## Cost: v3 vs v4 (Claude)

| | v3 | v4 | change |
|---|---:|---:|---:|
| Runs that did the right thing (`Agent`, through Catalyst) | 14/23 | 21/21 | |
| **Tokens in per correct result** | 3.22M (45.1M ÷ 14) | **2.28M** (47.9M ÷ 21) | **−29%** |
| **Wall time per correct result** | 4m53s | **3m04s** | **−37%** |

In v3, 8 runs reached the answer but created the wrong resource (`App`), so their cost bought
nothing. In v4 almost no cost goes to a wrong result.

A single run still uses about 16% more tokens than in v3 (2.28M on average). Most of the extra
is runs polling `diagrid_get_app` until the identity is ready (item 4 below) and searching for
`-o json` to see the answer (item 1). diagrid-ai#99 fixes both.

## What the instructions still get wrong

The runs found 8 places where the skills were wrong or missing. [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99) (in review) fixes all of
them. Counts are out of the 23 Claude and Codex runs.

| What | Runs |
|---|---:|
| The proof step doesn't say to use `-o json`, so the answer is hidden | 20/23 |
| The `Agent` endpoint isn't explained (`http://127.0.0.1:<port>` behind a tunnel) | 12/23 |
| Readiness and the first 502 behave differently from what the skill says | 12/23 |
| `.env` is assumed to be gitignored, never checked | 9/23 |
| The `diagrid_get_usage` response is described wrongly | 8/23 |
| `-v` prints a live token; the skill should say never to use it | 7/23 |
| Delete needs a preview call and a confirm call; the skill says one call | 7/23 |
| The app-tunnels rules forbid `call invoke`, which the proof step uses | 3/23 |

## Next

- Merge [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99), then re-run the Codex cells to check they create an `Agent`.
- CAP-2786: re-run with the durability steps after CAP-2550 merges.
