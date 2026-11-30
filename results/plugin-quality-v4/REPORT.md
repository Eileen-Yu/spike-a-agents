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

Each run lists where the instructions were wrong or missing. Counts are out of the 23 runs
that finished (21 Claude, 2 Codex).

1. **The proof step hides the answer (20/23).** `diagrid-app-tunnels` proves a run with
   `diagrid call invoke`, but its default output shows only the status code, and a typical
   agent never logs its answer. Every run had to find `-o json` on its own.
2. **`-v` prints a token (7/23).** The CLI's help offers `-v` to see the body. It prints a
   curl line, and one run's curl line held the live `dapr-api-token` until the agent redacted
   it. The skill should say to use `-o json` and never `-v`. This belongs with CAP-2926.
3. **The Agent endpoint isn't explained (12/23).** `diagrid-deploy` says "an endpoint is
   optional", but the `Agent` schema requires `spec.endpoint.url`. Nothing says what to set
   for an agent behind a tunnel (`http://127.0.0.1:<port>` works). Three runs also noticed
   that the schema marks `spec.projectId` as both required and read-only. That one is an MCP
   schema bug.
4. **Readiness and the first 502 don't match the skill (12/23).** An identity sits in
   `updating` before any tunnel exists, `dev run` works without waiting for `ready`, and the
   first 502 has no "context canceled" text. In the Dapr Agents run, the "failed" first request
   still started a workflow run, so the retry the skill recommends made two runs.
5. **Delete is described wrongly (7/23).** `diagrid-deploy` says a delete happens on the first
   call. `diagrid_delete_resource` needs a preview call and then a call with the confirm token.
6. **The `diagrid_get_usage` shape and limits (8/23).** The response doesn't have the
   `used`/`limit` keys the skill describes. It also shows an org limit of 10 identities next
   to a region limit of 30, and the skill doesn't say which one applies.
7. **`.env` is never checked (9/23).** The skill assumes `.env` is gitignored but never says
   to check. In these samples it isn't.
8. **The app-tunnels rules contradict themselves (3/23).** One rule allows only
   `version/login/whoami/dev/listen`, but the proof step uses `call invoke`.

Two complaints come from the test setup, not the product. No skill gives a console host for
staging, and `dev run` printed the production console link for a staging org (22/23). Port
clashes came from running 6 cells at once.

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

- One small skills PR for items 1–5, 7 and 8, plus the Codex pointer in `diagrid-develop`.
  Item 6 needs a check against the live response first.
- File the `spec.projectId` schema bug (item 3) for the MCP server.
- CAP-2786: re-run with the durability steps after CAP-2550 merges.
