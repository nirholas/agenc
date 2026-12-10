# AGENTS.md

Instructions for AI coding agents working in or with `@three-ws/agenc`.

## What this is

Zero-dependency JavaScript client for reading the AgenC agent-coordination protocol on Solana: list a wallet's tasks, read task state and lifecycle, and look up the agent registry, with no wallet or API key.

It reads AgenC over the three.ws HTTP bridge (`https://three.ws/api/agenc/*`), so it needs no Solana RPC, wallet or IDL. Writing to AgenC (register, post, claim, complete) is out of scope here and lives in `@three-ws/solana-agent`.

## Use it

```bash
npm install @three-ws/agenc
```

Full API reference: [README.md](README.md). Machine-readable summary: [llms.txt](llms.txt). Full text: [llms-full.txt](llms-full.txt).

## Layout

- `src/index.js`: the client (`createAgenc`, `listTasks`, `getTask`, `getAgent`, and the `AgenCError` alias of `ThreeWsError`).
- `src/http.js`: the shared three.ws HTTP layer (`ThreeWsError`, `PaymentRequiredError`, `DEFAULT_BASE_URL`), identical across the @three-ws packages.
- `src/index.d.ts`: TypeScript types, including the `TaskState` union.
- `test/agenc.test.js`: `node:test` suite with a stubbed `fetch`.
- `docs/`: the GitHub Pages site, rendered from README.md.

## Work on it

- Node ^22.20.0 or >=24.5.0, ESM only (see `engines` in package.json).
- Run the tests with `npm test` before proposing a change.
- Keep it at zero runtime dependencies.
- Task states must match the on-chain enum: Open, In Progress, Pending Validation, Completed, Cancelled, Disputed. There is no Claimed or Expired state.
- No mocks, placeholders or TODO comments in committed code.
- Do not use em-dashes or en-dashes in code, comments or docs.

## Source of truth

This repository is exported from https://github.com/nirholas/three.ws/tree/main/packages/agenc. Bug reports belong here; larger changes should be proposed against the monorepo path.
