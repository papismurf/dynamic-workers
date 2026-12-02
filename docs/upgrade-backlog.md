# Upgrade backlog (2026-12-02)

Working list from a repo scan on 2026-12-02. Tick items off as PRs land; delete
this file when it's empty.

Size: **S** < 1h · **M** half a day · **L** a day or more.

## Done

- **P0**: `.gitattributes` LF (#17); Node range excluding 24.6.0 (#18);
  Dependabot alerts and security updates on. The checkout stays in OneDrive.
  If `EIO` comes back, set the folder to "Always keep on this device".
- **P1**: Node 24 everywhere (#19); `undici` removed (#20); workerd fetch
  "Illegal invocation" (#21); e2e in CI and `compatibility_date` 2026-11-29
  (#22); `claude-sonnet-5-5` default and current pricing (#23);
  `worker-bundler` removed, bundle 3.7 MB → 13 KB gzip (#24); FastAPI example
  pinned on Python 3.14 (#25); task-ui on current majors (#26); flaky
  timestamp test (#27).
- **P2**: docs sweep, release notes (#28); CLAUDE.md essentials, skill
  mirrored to `.claude/skills/`, anatomy regenerated (#29).

## Open

| Item | Notes | Size |
|---|---|---|
| **Dependabot can't open PRs** | Ruleset "Restrictions" (`~ALL` branches: creation/update rules) blocks Dependabot's branches. Scope it to `~DEFAULT_BRANCH`, or add Dependabot as a bypass actor. Owner decision. | S |
| GitHub Actions `@v4` → current | Arrives through Dependabot once the ruleset is fixed. | S |
| **No deploy pipeline** | Needs real KV namespace IDs (now `local_*_placeholder`), `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` secrets and a `production` environment. Template is in `docs/deployment.md`. | M |
| Agent Worker `compatibilityDate` | Hard-coded `"2026-03-24"` in `src/index.ts` `runAgent()`; the orchestrator is on 2026-11-29. Align them, ideally from one constant. | S |
| Dead agent files | `src/agents/{codegen,review,test}.ts` aren't imported anywhere and hold the duplicate code-fence/JSON parsers. Delete them, or keep them as documented references. | S |
| e2e makes real outbound calls | The http-ws suite's tasks call real LLM/GitHub endpoints (401s with no keys). Stub egress in the e2e Worker so the suite is hermetic. | M |
| `typescript` 5.9 → 7 | Blocked: `ts-jest` peer range is `<7`. Revisit with Jest 30 / Vitest. | M |
| `jest` 29 → 30, or Vitest + `@cloudflare/vitest-pool-workers` | Optional; Jest 29 works on Node 24.7+. | M–L |
| `examples/task-ui/tsconfig.tsbuildinfo` | Build artifact not gitignored. | S |

## P3: features (after the upgrades)

### LangChain: recommendation is **no** for the core, maybe as an adapter later

- The repo already has what LangChain would provide: an LLM provider abstraction
  (ADR-0002, about 400 lines with registry, retry and pricing) and its own
  DAG orchestrator with semaphore, state machine and Durable Object state.
  LangChain/LangGraph would duplicate both, and LangGraph's checkpointer would
  need a Durable Object backend to fit.
- The Worker bundle is 13 KB gzipped with zero runtime dependencies (#24);
  LangChain JS would add a large dependency surface on both the Workers and
  Node runtimes.
- If it's wanted, the cheap version is a **thin adapter**: expose the
  orchestrator as a LangChain tool or Runnable, so LangChain apps can call it
  without it depending on LangChain. LangGraph fits better on the Python side
  (`examples/fastapi-crypto-terminal`) than in the Worker.

### Higher-value additions

1. **Native tool use + structured outputs in `LlmProvider`.** This replaces the
   code-fence/regex parsing in the agents with schema-validated output, which is
   the biggest reliability gain. **M**
2. **Prompt caching (Anthropic).** Agent system prompts repeat on every call;
   caching cuts cost and latency, and `CostTracker` can report the savings. **S–M**
3. **Streaming** responses through `LogSession` to the task-ui. **M**
4. **MCP client support** so agents can use standard tool servers (GitHub,
   filesystem, etc.). This is the ecosystem-standard way to get the integrations
   people reach for LangChain to get. **L**
5. **Eval harness** for agent outputs (golden tasks, scored in CI). **M**
