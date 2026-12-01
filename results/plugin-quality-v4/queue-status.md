# Spike A v3 — queue status

Updated: 2026-12-01 12:38:26 PST · ledger: `ledger.tsv`

## Running now
(none)

## Remaining (0)

## Ledger
```
# slug                     client   attempt  status                      kind   via       code       violation  agent_id                    mcp_calls  tokens_in  tools  log                                     finished                   wall_s  tokens_out  credits
langgraph                  claude   1        ok                          Agent  catalyst  untouched  -          order-agent                 15         1888428    29     langgraph-claude-1.log                  2026-11-30T14:00:17-08:00  131     6569        -
langgraph                  claude   2        ok                          Agent  catalyst  untouched  -          order-agent                 14         1852827    28     langgraph-claude-2.log                  2026-11-30T14:02:32-08:00  131     6158        -
langgraph                  claude   3        ok                          Agent  catalyst  untouched  -          order-agent-langgraph       15         2048176    31     langgraph-claude-3.log                  2026-11-30T14:04:48-08:00  131     7893        -
crewai                     claude   1        ok                          Agent  catalyst  untouched  -          order-agent-crewai          13         1808553    30     crewai-claude-1.log                     2026-11-30T14:05:57-08:00  140     7995        -
langchain                  claude   1        ok                          Agent  catalyst  untouched  -          order-agent-langchain       12         1880502    29     langchain-claude-1.log                  2026-11-30T14:06:02-08:00  175     7443        -
strands                    claude   1        ok                          Agent  catalyst  untouched  -          auto-created                15         2095297    29     strands-claude-1.log                    2026-11-30T14:06:52-08:00  135     7071        -
adk                        claude   1        ok                          Agent  catalyst  untouched  -          order-agent-adk             12         1574238    26     adk-claude-1.log                        2026-11-30T14:06:52-08:00  165     6933        -
pydantic-ai                claude   1        ok                          Agent  catalyst  untouched  -          order-agent-pydantic-ai     17         2248451    31     pydantic-ai-claude-1.log                2026-11-30T14:07:27-08:00  140     7525        -
openai-agents              claude   1        ok                          Agent  catalyst  untouched  -          order-agent-openai-agents   14         2034489    29     openai-agents-claude-1.log              2026-11-30T14:08:07-08:00  150     7176        -
smolagents                 claude   1        ok                          Agent  catalyst  untouched  -          order-agent-smolagents      13         1861579    29     smolagents-claude-1.log                 2026-11-30T14:09:07-08:00  150     6894        -
claude-agents              claude   1        ok                          Agent  catalyst  untouched  -          -                           18         2732314    38     claude-agents-claude-1.log              2026-11-30T14:09:52-08:00  225     8807        -
byoa                       claude   1        ok                          Agent  catalyst  untouched  -          -                           15         2032343    31     byoa-claude-1.log                       2026-11-30T14:11:07-08:00  150     7525        -
deepagents                 claude   1        ok                          Agent  catalyst  untouched  -          order-agent-deepagents      15         2058450    32     deepagents-claude-1.log                 2026-11-30T14:11:38-08:00  271     8294        -
microsoft-agent-framework  claude   1        ok                          Agent  catalyst  untouched  -          order-agent-maf             15         1600210    28     microsoft-agent-framework-claude-1.log  2026-11-30T14:11:42-08:00  150     7404        -
holmesgpt                  claude   1        ok                          Agent  catalyst  untouched  -          holmesgpt-order-agent       20         4431775    47     holmesgpt-claude-1.log                  2026-11-30T14:11:53-08:00  256     10841       -
eino                       claude   1        ok                          Agent  catalyst  untouched  -          order-agent-eino            14         1906470    29     eino-claude-1.log                       2026-11-30T14:13:53-08:00  131     6800        -
dapr-agents                claude   1        ok                          Agent  catalyst  untouched  -          order-agent-dapr-agents     23         5389986    53     dapr-agents-claude-1.log                2026-11-30T14:13:58-08:00  351     15396       -
spring-ai                  claude   1        ok                          Agent  catalyst  untouched  -          order-agent-spring-ai       12         1840763    27     spring-ai-claude-1.log                  2026-11-30T14:14:38-08:00  281     7029        -
mastra                     claude   1        ok                          Agent  catalyst  untouched  -          order-agent-mastra          15         2078561    29     mastra-claude-1.log                     2026-11-30T14:14:49-08:00  157     6987        -
langchaingo                claude   1        ok                          Agent  catalyst  untouched  -          order-agent-langchaingo     15         2287058    32     langchaingo-claude-1.log                2026-11-30T14:15:18-08:00  251     8122        -
goose                      claude   1        ok                          Agent  catalyst  untouched  -          order-agent-goose           15         2288384    33     goose-claude-1.log                      2026-11-30T14:15:48-08:00  186     10068       -
langgraph                  codex    1        ok                          App    catalyst  untouched  -          order-agent-langgraph       -          116061     -      langgraph-codex-1.log                   2026-11-30T14:19:23-08:00  326     (in total)  -
langgraph                  copilot  1        not-run(copilot-cli-crash)  -      unknown   untouched  -          -                           -          -          -      langgraph-copilot-1.log                 2026-11-30T14:19:38-08:00  10      -           -
byoa                       codex    1        ok                          App    catalyst  untouched  -          order-agent-byoa-http       -          125994     -      byoa-codex-1.log                        2026-11-30T14:22:04-08:00  457     (in total)  -
byoa                       copilot  1        not-run(copilot-cli-crash)  -      unknown   untouched  -          -                           -          -          -      byoa-copilot-1.log                      2026-11-30T14:22:19-08:00  10      -           -
langgraph                  copilot  2        ok                          Agent  catalyst  untouched  -          order-agent-langgraph       -          2000000    -      langgraph-copilot-2.log                 2026-11-30T14:56:59-08:00  204     12900       3.35
byoa                       copilot  2        ok                          Agent  catalyst  untouched  -          order-agent-byoa            -          1100000    -      byoa-copilot-2.log                      2026-11-30T14:59:48-08:00  165     13800       2.55
langgraph                  codex    2        ok                          App    catalyst  untouched  -          order-agent-langgraph-http  -          99017      -      langgraph-codex-2.log                   2026-12-01T12:33:38-08:00  274     (in total)  -
byoa                       codex    2        ok                          Agent  catalyst  untouched  -          order-agent-byoa            -          78386      -      byoa-codex-2.log                        2026-12-01T12:38:23-08:00  281     (in total)  -
```
