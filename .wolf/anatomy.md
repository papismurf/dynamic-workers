# anatomy.md

> Auto-maintained by OpenWolf. Last scanned: 2026-12-02T17:59:39.183Z
> Files: 188 tracked | Anatomy hits: 0 | Misses: 0

## ./

- `.dev.vars` — Copy to .dev.vars for local development (read by `wrangler dev`) and/or (~318 tok)
- `.dockerignore` — Docker ignore rules (~41 tok)
- `.gitattributes` — Git attributes (~59 tok)
- `.gitignore` — Git ignore rules (~30 tok)
- `.nvmrc` (~1 tok)
- `CLAUDE.md` — OpenWolf (~57 tok)
- `docker-compose.dev.yml` — Development override — runs `wrangler dev` with hot reload. (~498 tok)
- `docker-compose.prod.yml` — Production override — runs `wrangler deploy` against Cloudflare. (~411 tok)
- `docker-compose.yml` — Docker Compose services (~231 tok)
- `Dockerfile` — Docker container definition (~502 tok)
- `jest.config.ts` — Jest test configuration (~936 tok)
- `LICENSE` — Project license (~4214 tok)
- `package-lock.json` — npm lock file (~61230 tok)
- `package.json` — Node.js package manifest (~496 tok)
- `playwright.config.ts` — Playwright test configuration (~686 tok)
- `README.md` — Project documentation (~4577 tok)
- `RELEASE_NOTES.md` — Agent Orchestrator v0.1.0 — Initial Release 🚀 (~1160 tok)
- `tsconfig.json` — TypeScript configuration (~199 tok)
- `tsconfig.node.json` — ) runs on Node, not the Workers runtime, (~125 tok)
- `tsconfig.test.json` — /*.ts", (~140 tok)
- `wrangler.jsonc` (~378 tok)

## .claude/

- `settings.json` (~441 tok)
- `settings.local.json` (~342 tok)

## .claude/rules/

- `openwolf.md` (~313 tok)

## .cursor/skills/principal-software-engineer/

- `SKILL.md` — Principal Software Engineer (~1128 tok)

## .github/

- `dependabot.yml` — Dependabot version updates. Cooldowns let new releases settle before a PR (~513 tok)

## .github/workflows/

- `ci.yml` — CI: CI (~632 tok)
- `claude-code-review.yml` — /*.ts" (~410 tok)
- `claude.yml` — CI: Claude Code (~539 tok)
- `crypto-payments-ci.yml` — CI: crypto-payments example CI (~327 tok)

## .wrangler/state/v3/cache/miniflare-CacheObject/

- `metadata.sqlite-shm` (~8738 tok)
- `metadata.sqlite-wal` (~2205 tok)

## .wrangler/state/v3/do/agent-orchestrator-CostTracker/

- `metadata.sqlite-shm` (~8739 tok)
- `metadata.sqlite-wal` (~2206 tok)

## .wrangler/state/v3/do/agent-orchestrator-LogSession/

- `metadata.sqlite-shm` (~8739 tok)
- `metadata.sqlite-wal` (~2206 tok)

## .wrangler/state/v3/do/agent-orchestrator-TaskManager/

- `metadata.sqlite-shm` (~8739 tok)
- `metadata.sqlite-wal` (~2206 tok)

## .wrangler/state/v3/kv/miniflare-KVNamespaceObject/

- `metadata.sqlite-shm` (~8739 tok)
- `metadata.sqlite-wal` (~2206 tok)

## docs/

- `agents.md` — Agent Types & Tool API (~2004 tok)
- `api-reference.md` — API Reference (~1937 tok)
- `architecture.md` — Architecture (~3975 tok)
- `configuration.md` — Configuration Reference (~1628 tok)
- `deployment.md` — Deployment Guide (~2048 tok)
- `docker.md` — Docker & Docker Compose (~1665 tok)
- `platform-agnostic-feasibility.md` — Feasibility Deep Dive: Making the Agent Orchestrator Platform-Agnostic (~3903 tok)
- `research-brief.md` — Research Brief: Cloudflare Dynamic Workers (~2411 tok)
- `security.md` — Security Model (~1572 tok)
- `technical-summary.md` — Technical Summary — Platform-Agnostic Orchestrator + Crypto-Payments Example (~1595 tok)
- `upgrade-backlog.md` — Upgrade backlog (2026-12-02) (~1933 tok)

## docs/adr/

- `0001-runtime-compute-abstraction.md` — ADR-0001: Runtime / Compute Abstraction (decouple from Cloudflare Worker Loader) (~643 tok)
- `0002-llm-provider-abstraction.md` — ADR-0002: LLM Provider Abstraction (~555 tok)
- `0003-payment-provider-abstraction.md` — ADR-0003: Payment Provider Abstraction (example app) (~541 tok)
- `0004-state-and-observability-portability.md` — ADR-0004: State & Observability Portability (~429 tok)

## examples/crypto-payments/

- `package-lock.json` — npm lock file (~4774 tok)
- `package.json` — Node.js package manifest (~145 tok)
- `README.md` — Project documentation (~1176 tok)
- `tsconfig.json` — TypeScript configuration (~116 tok)

## examples/crypto-payments/src/

- `config.ts` — Exports AppConfig, loadConfig (~364 tok)
- `crypto.ts` — Compute a hex HMAC-SHA256 of `payload` with `secret`. (~201 tok)
- `main.ts` — Executable entry point for the crypto-payments example. (~202 tok)
- `money.test.ts` (~310 tok)
- `money.ts` — Currency-aware conversion between integer minor units and the decimal (~503 tok)
- `payment-service.test.ts` — Declares service (~488 tok)
- `payment-service.ts` — Thin application service over a {@link PaymentProvider}. All business logic (~550 tok)
- `server.ts` — Provider-agnostic REST routing. Returns null for unknown routes. The webhook (~1314 tok)
- `types.ts` — Payment domain types + the PaymentProvider port. (~868 tok)

## examples/crypto-payments/src/providers/

- `coinbase.ts` — Coinbase Commerce timeline status -> normalized status. (~1315 tok)
- `mock.ts` — Deterministic, network-free provider for local demos and tests. Charges are (~765 tok)
- `paypal.test.ts` — Build a fetch stub that routes by URL path. PayPal calls the OAuth token (~1107 tok)
- `paypal.ts` — PayPal adapter using the Orders API v2. Unlike Stripe/Coinbase (local HMAC), (~1884 tok)
- `registry.test.ts` — Declares provider (~1202 tok)
- `registry.ts` — Build a {@link PaymentProvider} from an id + credentials. Adding a provider (~457 tok)
- `stripe.ts` — Max age (seconds) allowed for a webhook timestamp; guards replay. (~1656 tok)

## examples/fastapi-crypto-terminal/

- `docker-compose.yml` — Docker Compose services (~64 tok)
- `Dockerfile` — Docker container definition (~56 tok)
- `README.md` — Project documentation (~748 tok)
- `requirements.in` — Direct dependencies. Regenerate the pinned requirements.txt with: (~70 tok)
- `requirements.txt` — Python dependencies (~376 tok)

## examples/fastapi-crypto-terminal/app/

- `__init__.py` (~0 tok)
- `config.py` — Declares Settings (~242 tok)
- `main.py` — FastAPI Crypto Price Terminal — powered by Dynamic Workers. (~2318 tok)
- `models.py` — Declares CoinPrice (~364 tok)
- `orchestrator.py` — Client for the Dynamic Workers Agent Orchestrator API. (~2705 tok)
- `prices.py` — Live crypto price fetcher using the CoinGecko free API. (~1023 tok)

## examples/fastapi-crypto-terminal/app/static/

- `.gitkeep` (~0 tok)

## examples/fastapi-crypto-terminal/app/templates/

- `terminal.html` — Crypto Terminal — Dynamic Workers (~3560 tok)

## examples/task-ui/

- `.dockerignore` — Docker ignore rules (~7 tok)
- `Dockerfile` — Docker container definition (~45 tok)
- `index.html` — Dynamic Workers — Task UI (~131 tok)
- `package-lock.json` — npm lock file (~17160 tok)
- `package.json` — Node.js package manifest (~218 tok)
- `README.md` — Project documentation (~733 tok)
- `tsconfig.json` — TypeScript configuration (~129 tok)
- `vite.config.ts` — Vite build configuration (~177 tok)

## examples/task-ui/src/

- `App.tsx` — queryClient (~370 tok)
- `index.css` — Styles: 3 rules (~71 tok)
- `main.tsx` — root (~85 tok)
- `vite-env.d.ts` — / <reference types="vite/client" /> (~11 tok)

## examples/task-ui/src/api/

- `client.ts` — Derive the WebSocket base URL from the HTTP base URL. (~480 tok)
- `types.ts` — Mirrors src/types.ts from the orchestrator Worker. (~735 tok)

## examples/task-ui/src/components/

- `LogStream.tsx` — LEVEL_COLORS — uses useState, useEffect (~1187 tok)
- `ReviewPanel.tsx` — DiffViewer — uses useEffect, useState (~2447 tok)
- `TaskCard.tsx` — When true, shows a "View details" link. Set to false on the TaskPage itself. (~2006 tok)
- `TaskForm.tsx` — Agent type metadata (~4567 tok)
- `UsageSidebar.tsx` — FILTER_LABELS (~1122 tok)

## examples/task-ui/src/hooks/

- `useTask.ts` — Exports useTask (~204 tok)
- `useTaskStream.ts` — Exports useTaskStream (~704 tok)
- `useUsage.ts` — Exports TimeFilter, useUsage (~161 tok)

## examples/task-ui/src/pages/

- `HomePage.tsx` — Individual task card that fetches its own data (~1542 tok)
- `TaskPage.tsx` — ErrorBanner (~2387 tok)

## src/

- `env.d.ts` — Declares Env (~210 tok)
- `gateway.test.ts` — HttpGateway tests. These exercise the egress allow-list, credential (~1622 tok)
- `gateway.ts` — HttpGateway — intercepts every outbound fetch() and connect() from (~792 tok)
- `index.test.ts` — Router tests for the orchestrator Worker. These drive default.fetch() (~3028 tok)
- `index.ts` — Agent Orchestrator — main entry point. (~6819 tok)
- `observability.test.ts` — LogSession + DynamicWorkerTail tests. (~1848 tok)
- `observability.ts` — API routes: GET (1 endpoints) (~1222 tok)
- `state.test.ts` — TaskManager + CostTracker DO tests. The in-memory storage fake from (~3291 tok)
- `state.ts` — API routes: PUT (2 endpoints) (~1534 tok)
- `types.ts` — FileSystem binding — scoped to a specific repository directory. (~1642 tok)

## src/agents/

- `codegen.ts` — CodeGen Agent — generates new code from a natural language spec and file context. (~1686 tok)
- `review.ts` — Review Agent — performs code review, identifies bugs, suggests improvements. (~1854 tok)
- `runners.ts` — In-process agent implementations (codegen / test / review). (~2302 tok)
- `source.test.ts` — Agent source registry: each AgentType maps to the right embedded source (~549 tok)
- `source.ts` — Agent source code registry — returns the source for each agent type. (~3491 tok)
- `test.ts` — Test Agent — writes and validates unit/integration tests. (~1837 tok)

## src/bindings/

- `filesystem.test.ts` — FileSystem binding tests. Every method hits the GitHub Contents API via (~1664 tok)
- `filesystem.ts` — FileSystem RPC binding — exposes read/write/list/delete scoped to a GitHub repo. (~1066 tok)
- `git.test.ts` — Git binding tests. The commit path chains four GitHub API calls (~1890 tok)
- `git.ts` — Git RPC binding — exposes branch, commit, diff, push operations (~1786 tok)
- `llm.test.ts` — LLM binding tests — provider routing, credential placement, retry/backoff (~1760 tok)
- `llm.ts` — Optional base URL override for OpenAI-compatible / self-hosted models. (~411 tok)
- `memory.test.ts` — Memory binding tests — namespace scoping, TTL, list-prefix stripping. (~537 tok)
- `memory.ts` — Memory RPC binding — persists learnings, conventions, and context (~372 tok)
- `search.test.ts` — CodeSearch binding tests. Covers grep pattern assembly, glob-to-regex for (~1212 tok)
- `search.ts` — CodeSearch RPC binding — search code, find files, and extract symbols (~1513 tok)

## src/core/

- `decompose.ts` — Break a task request into a dependency graph of subtasks. Pure and (~431 tok)
- `id.ts` — Runtime-neutral id helpers. (~268 tok)
- `memory-state-store.ts` — Non-durable, in-process StateStore for local dev, tests, and single-node (~905 tok)
- `orchestrator.test.ts` — Orchestrator core tests — dependency-wave scheduling, self-heal, review (~2873 tok)
- `orchestrator.ts` — Max agents allowed to run concurrently across all in-flight tasks. (~2606 tok)
- `ports.ts` — Ports (interfaces) for the runtime-neutral orchestration core. Adapters live (~455 tok)
- `semaphore.test.ts` — Declares sem (~312 tok)
- `semaphore.ts` — Minimal counting semaphore used to bound how many agents run concurrently. (~309 tok)
- `state-machine.ts` — Runtime-neutral task state-machine helpers. (~478 tok)

## src/local/

- `config.test.ts` — Declares cfg (~409 tok)
- `config.ts` — Environment-driven configuration for the local (no-Cloudflare) runtime. (~396 tok)
- `log-hub.ts` — In-process log sink + fan-out. The local counterpart of the Cloudflare (~336 tok)
- `main.ts` — Executable entry point for the local (no-Cloudflare) runtime. (~71 tok)
- `server.test.ts` — REST routing tests for the local server. Drives handleRest() directly with a (~1114 tok)
- `server.ts` — Local HTTP server — the no-Cloudflare entry point. Exposes the same REST (~1720 tok)

## src/providers/llm/

- `anthropic.ts` — Anthropic Messages API adapter (`POST /v1/messages`). System messages are (~813 tok)
- `index.ts` (~146 tok)
- `openai-compatible.ts` — Adapter for any OpenAI Chat Completions-compatible endpoint (~750 tok)
- `pricing.test.ts` (~421 tok)
- `pricing.ts` — Per-model pricing table (USD per 1M tokens). Used to estimate cost from (~895 tok)
- `registry.test.ts` — Provider registry + adapter tests. fetch is stubbed via the shared route (~1921 tok)
- `registry.ts` — Build an {@link LlmProvider} from configuration. Adding a new provider is a (~623 tok)
- `retry.test.ts` — Deterministic: inject a no-op sleep so no wall-clock time passes. (~382 tok)
- `retry.ts` — HTTP status codes / substrings that indicate a transient, retryable error. (~479 tok)
- `types.ts` — Provider-agnostic LLM layer. (~484 tok)

## src/runtime/

- `egress.test.ts` — API routes: GET (4 endpoints) (~524 tok)
- `egress.ts` — Runtime-neutral egress policy: a domain allowlist plus credential injection. (~710 tok)
- `local.test.ts` — LocalRuntime tests — verify an agent runs in-process against a stubbed LLM (~1157 tok)
- `local.ts` — LocalRuntime — runs agents in-process against injected capability bindings. (~1540 tok)

## tests/e2e/

- `errors.spec.ts` — Error-path smoke: malformed input, unknown ids, and invalid verbs. (~482 tok)
- `fixtures.ts` — Shared Playwright fixtures for the e2e suite. (~484 tok)
- `perf.spec.ts` — Performance sanity check — submit N tasks concurrently, assert that no (~444 tok)
- `rest.spec.ts` — REST smoke tests — hit the live wrangler dev server across every public (~469 tok)
- `websocket.spec.ts` — WebSocket streaming. Uses the `ws` npm client (not the browser's WebSocket) (~713 tok)

## tests/helpers/

- `clock.ts` — Virtual clock used by the KV TTL simulation and anywhere tests need to (~188 tok)
- `cloudflare-workers.ts` — Shim for the virtual `cloudflare:workers` module — loaded by jest via (~594 tok)
- `ctx.ts` — ExecutionContext fake: tracks waitUntil() promises so tests can await (~378 tok)
- `do.ts` — Durable Object namespace + stub fakes. (~866 tok)
- `env.ts` — Test env factory — composes the individual fakes into an object shaped (~1002 tok)
- `fetch.ts` — Route-based fetch stub. Tests register matchers against (~1032 tok)
- `kv.ts` — In-memory KVNamespace fake. Implements the subset of the KV API used by (~756 tok)
- `loader.ts` — Fake implementation of the Worker Loader binding. src/index.ts calls (~413 tok)
- `setup-worker-globals.ts` — Jest setup: install Cloudflare Workers runtime globals that Node/undici does (~502 tok)
- `storage.ts` — Minimal in-memory DurableObjectStorage shaped after the subset used by (~242 tok)
- `ws.ts` — WebSocketPair shim for Node-side tests of observability.ts. The real (~734 tok)

## tests/integration/

- `cost-aggregation.test.ts` — Integration: cost tracking. After a full codegen run the /usage endpoint (~771 tok)
- `memory-persistence.test.ts` — Integration: KV-backed agent memory survives across tasks. We write a (~490 tok)
- `retry-self-heal.test.ts` — Integration: retry + self-healing. The first CodeGen invocation returns (~823 tok)
- `review-reject.test.ts` — Integration: review rejection path. The task ends up in failed state with (~698 tok)
- `task-lifecycle.test.ts` — Integration: full task lifecycle — create → run → review → approve → PR. (~1082 tok)
