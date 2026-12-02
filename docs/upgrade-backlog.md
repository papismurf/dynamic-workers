# Upgrade backlog (2026-12-02)

Working list from a repo scan on 2026-12-02, after #13 (deps/ERESOLVE),
#14 (Dependabot) and #15 (CI bundle check + audit + `.nvmrc`). Tick items off
as PRs land; delete this file when it's empty.

Size: **S** < 1h · **M** half a day · **L** a day or more.

## P0: blocks clean local work

- [ ] **Move the checkout out of OneDrive** (in progress). Files On-Demand makes
      `node_modules` and `.wrangler` online-only, which causes `EIO` / "cloud file
      provider exited unexpectedly". After the move: delete `node_modules`, then run
      `npm ci`. **S**
- [ ] **Add `.gitattributes` (`* text=auto eol=lf`)** and renormalize. 105 files
      in the local checkout differ from git only by CRLF. The real local changes
      are `.wolf/*` and `.claude/settings.local.json`. **S**
- [ ] **Use Node 22 locally (`.nvmrc`).** On Node 24, Jest 29 + `--experimental-vm-modules`
      fails 4 unit and 4 integration suites with `module is already linked`. WSL is on
      24.6, Windows on 24.21; CI runs 22. **S**
- [ ] **Repo settings: enable Dependabot alerts + security updates.** Both are
      currently disabled. `dependabot.yml` only does version updates. **S**

## P1: outdated dependencies and runtime

| Item | Now | Latest | Notes | Size |
|---|---|---|---|---|
| `@cloudflare/worker-bundler` | 0.0.4 | 0.2.6 | The only runtime dependency, used by `runAgent()`. 0.x, so expect breaking API changes: read the changelog first. | M |
| `jest` / `@types/jest` | 29.7 | 30.x | Check that Jest 30 fixes the Node 24 ESM error. Alternative: move to Vitest + `@cloudflare/vitest-pool-workers` (tests run inside workerd, Cloudflare's supported path). | M–L |
| `typescript` | 5.9 | 7.0 | TS 7 is the native (Go) compiler. Check `ts-jest`/`tsx` compatibility before bumping; staying on 5.9 is fine short-term. | M |
| Node runtime | 20 (Dockerfiles), 22 (CI) | — | Node 20 went EOL in Apr 2026. Move the Dockerfiles to 22 now; go to 24 after the Jest item. Node 22 itself goes EOL in Apr 2027. | S |
| `@types/node` | ^20 | — | Match the runtime major (22). | S |
| `undici` | ^6 | 8.x | Dev dependency; two majors behind. | S |
| `compatibility_date` | 2026-03-24 | — | Bump in `wrangler.jsonc` and re-run the tests and dry-run. | S |
| GitHub Actions | `checkout@v4`, `setup-node@v4` | v7 | Dependabot will open grouped PRs; review and merge them. | S |
| `examples/task-ui` | — | — | `react-router-dom` 6→7, `zod` 3→4, `@hookform/resolvers` 3→5+. Vite and `@vitejs/plugin-react` majors also need checking. | M |
| `examples/fastapi-crypto-terminal` | `>=` floors, no lockfile; `python:3.12-slim` | — | Pin with a lockfile (uv), bump Python. | S |

## P1: stale functionality

- [ ] **Default model is `claude-sonnet-4-20250514`** in `wrangler.jsonc`,
      `src/local/config.ts`, `tests/helpers/env.ts`, the task-ui form, the FastAPI
      example and the docs. Move to a current model and make it configurable in one
      place. **S**
- [ ] **`src/providers/llm/pricing.ts`** only covers Claude 3.5/4 and GPT-4o-era
      models. Add current models and prices, and decide how unknown models are
      priced. **S**
- [ ] **Bundle size: 3.7 MB gzipped** (`wrangler deploy --dry-run`). That's over the
      Workers free-plan limit (3 MB). Run with `--metafile` to find what dominates.
      **M**
- [ ] **No deploy pipeline.** The facilityadmin-ui deploy workflows don't fit yet.
      Prerequisites: real KV namespace IDs (currently `local_*_placeholder`),
      `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets, and GitHub
      environments. Then add a `workflow_dispatch` deploy, and deploy on merge to
      main once trusted. **M**
- [ ] **Playwright e2e isn't in CI** (`ci.yml` excludes it on purpose). Add a
      separate job once the deploy secrets exist, or run it against local
      `wrangler dev`. **M**
- [ ] **Duplicate output parsers.** The same code-fence regex is in
      `src/agents/codegen.ts:163` and `src/agents/runners.ts:45`, and the JSON
      extraction is in `review.ts:174` and `runners.ts:232`. Pull them into one
      helper, or remove them entirely with structured outputs (see the
      Features section). **S**

## P2: docs, agent instructions, skills

Do these last, after P0/P1 land, so they describe the final state.

| File | What's stale |
|---|---|
| `README.md` | "Node.js >= 18" (should be 22, see `.nvmrc`). The CI/CD examples use `@v4` actions and miss the new CI steps. The model ID needs updating. |
| `docs/deployment.md` | GitHub Actions examples (actions versions, `npm ci`, no bundle/audit steps). Needs a real deploy section once the pipeline exists. |
| `docs/docker.md` | Says "alpine + node 20", but `Dockerfile` is `node:20-slim`. Update after the Node bump. |
| `docs/configuration.md`, `docs/api-reference.md` | Old model IDs (`claude-sonnet-4-20250514`, `claude-opus-4-20250514`, `gpt-4o*`). |
| `docs/research-brief.md`, `docs/architecture.md` | `worker-bundler` v0.0.4 described as experimental. Revisit after the 0.2.x upgrade. |
| `docs/platform-agnostic-feasibility.md` | Phase E "wire the quality gate into CI" is now done; mark it. |
| `RELEASE_NOTES.md` | No entries for #13–#15. |
| `CLAUDE.md` | Only points at OpenWolf. Add project essentials: commands (3 typechecks, unit/integration/e2e), Node 22, "run npm from Windows if node_modules was installed there", CI gates. |
| `.cursor/skills/principal-software-engineer/SKILL.md` | The quality gate is missing `typecheck:node`, `typecheck:test`, the wrangler dry-run and Node 22. It also lives only under `.cursor/`, so Claude Code doesn't load it; mirror it to `.claude/skills/`. |
| `.wolf/anatomy.md` | Regenerate after the upgrades (the local copy has large uncommitted deletions). |
| `examples/*/README.md` | Update after each example's dependency bump. |

## P3: features (after the upgrades)

### LangChain: recommendation is **no** for the core, maybe as an adapter later

- The repo already has what LangChain would provide: an LLM provider abstraction
  (ADR-0002, about 400 lines with registry, retry and pricing) and its own
  DAG orchestrator with semaphore, state machine and Durable Object state.
  LangChain/LangGraph would duplicate both, and LangGraph's checkpointer would
  need a Durable Object backend to fit.
- The bundle is already over the free-plan size limit; LangChain JS adds a
  large dependency surface on both the Workers and Node runtimes.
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
