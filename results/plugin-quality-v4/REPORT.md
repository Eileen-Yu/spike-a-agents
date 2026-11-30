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
| Codex | 2/2, both `App` | 2/2, **both still `App`** |
| Copilot | 2/2, LangGraph `App`, BYOA `Agent` | **2/2, both `Agent`** (CLI pinned to 1.0.114, see below) |
| Claude tokens in, median (range) | 1.82M (1.45–3.80M) | 2.03M (1.57–5.39M) |
| Claude wall time, median | 2m51s | 2m30s |
| Claude MCP calls, average | 13.2 | 15.1 |
| User code changed | 0 | 0 |

**The main fix worked for Claude.** "App instead of Agent" (CAP-2876) is gone from Claude
runs: 21/21 created an `Agent`. Each run also proved its request through Catalyst, with the
agent's own log showing the request arrive.

**Codex didn't pick up the fix.** Both Codex runs created an `App`. Codex loaded
`diagrid-develop`, which says to create the App first, and it never reached the "connect an
agent you already have" path in `diagrid-deploy`. A one-line pointer from `diagrid-develop`
to that path should fix it.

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

## Problems with the run itself

- **Copilot ran on an older CLI.** Copilot CLI 1.0.117 crashes on this Mac (macOS 14.1)
  before it reads the prompt: its native module needs a newer system library. The first two
  Copilot attempts died this way and are marked `not-run` in the ledger. I re-ran both cells
  with `SPIKE_COPILOT_VERSION=1.0.114`, which passes `--prefer-version 1.0.114`. The model was
  GPT-6 Luna, the same as in v3. LangGraph: `Agent`, 2.0M tokens, 3m24s, 3.35 AI credits.
  BYOA: `Agent`, 1.1M tokens, 2m45s, 2.55 AI credits.
- **The grader was wrong twice; fixed.** `run-matrix-loop.sh` took the last "kind … App" it
  found in the RESULT block. In two Claude runs that was a quote in the findings list, so it
  graded them as `App`. It now reads the "resource kind" line, and I corrected the two ledger
  rows. I checked v3 the same way: all 11 of its `App` grades were correct.
- Two LangGraph × Claude runs ran at the same time, and the second reused the `order-agent`
  that the first had just created.

## Next

- Merge [diagrid-ai#99](https://github.com/diagridio/diagrid-ai/pull/99), then re-run the Codex cells to check they create an `Agent`.
- CAP-2786: re-run with the durability steps after CAP-2550 merges.
