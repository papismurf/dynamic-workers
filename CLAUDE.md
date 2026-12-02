# OpenWolf

@.wolf/OPENWOLF.md

This project uses OpenWolf for context management. Read and follow .wolf/OPENWOLF.md every session. Check .wolf/cerebrum.md before generating code. Check .wolf/anatomy.md before reading files.


# Project essentials

Agent orchestrator: a Cloudflare Worker (`src/index.ts`, Durable Objects,
Worker Loader) plus a local Node runtime (`src/local`) sharing one core
(`src/core`). Examples live in `examples/` and have their own toolchains.

## Commands

Node 24.7+ (`.nvmrc`). Avoid 24.6.0: its ESM bug breaks Jest with "module is
already linked".

```bash
# The CI quality gate. Run it before every commit.
npm run typecheck && npm run typecheck:node && npm run typecheck:test
npm run test:unit && npm run test:integration
npx wrangler deploy --dry-run --outdir "${TMPDIR:-/tmp}/wb"   # bundle check
npm audit --audit-level=high

# E2E (CI job `e2e`): boots wrangler dev --local, needs no secrets
npx playwright test --project http-ws
```

- `jest --selectProjects` is variadic: put `--` before a test path.
- `examples/crypto-payments`: has its own CI (`npm test`).
- `examples/task-ui`: not in CI. Run `npm run build` there after touching it.
- `examples/fastapi-crypto-terminal`: `requirements.txt` is generated with
  `uv pip compile requirements.in -o requirements.txt --python-version 3.14`.

## Gotchas

- The checkout is in OneDrive. Files On-Demand can make `node_modules` or
  `.wrangler` online-only, which shows up as `EIO` read errors. Report it; don't
  change file attributes.
- If `node_modules` was installed from Windows (win32 workerd and esbuild
  binaries), run npm from Windows when working in WSL: `cmd.exe /c "npm ..."`.
- Agent sources (`src/agents/source.ts`) go to Worker Loader as-is. Their only
  allowed import is `cloudflare:workers` (enforced by `source.test.ts`).
- LLM providers must call `fetch` bound to `globalThis` (workerd throws
  "Illegal invocation" otherwise).
- Current Claude models reject a non-default `temperature`; don't send it.
- Default model: `DEFAULT_LLM_MODEL` in `wrangler.jsonc` and
  `src/local/config.ts`. Prices: `src/providers/llm/pricing.ts`.
- `.gitattributes` forces LF line endings.
