# Spike A v3 — queue status

Updated: 2026-11-30 16:14:48 PST · ledger: `ledger.tsv`

## Running now
(none)

## Remaining (0)

## Ledger
```
# slug     client  attempt  status               kind   via       code     violation  agent_id               mcp_calls  tokens_in  tools  log                     finished                   wall_s  tokens_out  credits  skill  wrapper  crash_claim  wf_runs  wf_completed  run_id                 run_status
langgraph  claude  1        not-run(mcp-signin)  Agent  catalyst  changed  -          -                      0          827799     16     langgraph-claude-1.log  2026-11-30T15:20:37-08:00  219     6767        -        yes    yes      fail         0        0             -                      -
langgraph  claude  2        not-run(mcp-signin)  Agent  unknown   changed  -          order-agent            0          1249972    21     langgraph-claude-2.log  2026-11-30T15:24:36-08:00  234     8286        -        yes    yes      fail         0        0             -                      -
langgraph  claude  3        not-run(mcp-signin)  Agent  catalyst  changed  -          -                      0          973837     17     langgraph-claude-3.log  2026-11-30T15:28:10-08:00  209     6342        -        yes    yes      fail         0        0             -                      -
byoa       claude  1        not-run(mcp-signin)  Agent  unknown   changed  -          -                      0          783925     13     byoa-claude-1.log       2026-11-30T15:30:03-08:00  108     9794        -        yes    yes      fail         0        0             -                      -
langgraph  claude  4        ok                   Agent  catalyst  changed  -          order-agent-langgraph  12         2818638    35     langgraph-claude-4.log  2026-11-30T16:11:35-08:00  214     14852       -        yes    yes      ok           2        2             order42-crash-1        COMPLETED
byoa       claude  2        ok                   Agent  catalyst  changed  -          order-agent-durable    11         1843721    24     byoa-claude-2.log       2026-11-30T16:14:44-08:00  183     13747       -        yes    yes      ok           1        1             order-42-crash-161311  COMPLETED
```
