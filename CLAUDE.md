# CLAUDE.md

This file provides context for AI assistants working on the spanDEX codebase.

## Project Overview

spanDEX is an open source meta-aggregation library for DEX (Decentralized Exchange) token swaps. It fetches quotes from multiple DEX aggregators in parallel, simulates them onchain, selects the best quote via configurable strategies, and executes swaps with built-in failover. The project is maintained by Fabric (https://withfabric.xyz).

## Repository Structure

```
packages/
  core/              Core TypeScript library (@spandex/core)
    lib/
      aggregators/   Provider adapters (0x, Kyber, Odos, LiFi, Relay, Fabric)
      util/          Helpers (logger, performance, pricing, netOutputs)
      wire/          Streaming/proxy transport (serde, streams, proxy)
    index.ts         Public API exports
  react/             React hooks & context (@spandex/react)
    lib/
      hooks/         useQuote, useQuotes
      context/       SpandexProvider
    test/            Test mocks, constants, utils
    test-setup.ts    happy-dom environment setup
examples/
  react/             Full React app (TanStack Start + Vite + TailwindCSS)
  hono/              Hono backend server example
site/                Vocs-powered documentation site
scripts/
  build-packages.ts  TypeScript build orchestrator
  clean              Cleanup script
  localqa            Local QA script
```

## Tech Stack

- **Language**: TypeScript (strict mode, ES2021 target, NodeNext module resolution)
- **Runtime & Package Manager**: Bun
- **Web3**: viem (core), wagmi (React hooks)
- **React**: React 19, TanStack Query for data fetching
- **Test Runner**: Bun's built-in test runner with happy-dom for React tests
- **Linter/Formatter**: Biome
- **Versioning**: Changesets
- **CI**: GitHub Actions

## Essential Commands

```bash
bun install                # Install all workspace dependencies
bun run build              # Build all packages (ESM + CJS + types)
bun test                   # Run all tests with coverage
bun run lint               # Check formatting and linting (Biome)
bun run lint:fix           # Auto-fix lint/format issues
```

### Targeted commands

```bash
bun ./scripts/build-packages.ts core    # Build only core package
bun ./scripts/build-packages.ts react   # Build only react package
bun test --cwd packages/core            # Test only core package
bun test --cwd packages/react           # Test only react package
```

### Documentation and examples

```bash
bun --cwd site run dev          # Start docs dev server
bun run example:react:dev       # Start React example app
```

## Code Style & Conventions

### Formatting (Biome)
- 2-space indentation
- 100-character line width
- Double quotes for JavaScript/TypeScript strings
- Imports are auto-organized

### Linting rules
- `noUnusedImports`: error
- `noUnusedVariables`: warn
- All recommended Biome rules are enabled

### Naming conventions
- **Files/functions**: camelCase (e.g., `getQuote.ts`, `selectQuote`)
- **Types/classes**: PascalCase (e.g., `SuccessfulSimulatedQuote`, `Aggregator`)
- **Modules**: ESM with `.js` extensions in import paths

### TypeScript
- Strict mode enabled with additional strictness flags: `noUncheckedIndexedAccess`, `noImplicitOverride`, `noUnusedLocals`, `noUnusedParameters`
- `verbatimModuleSyntax` is on — use `import type` for type-only imports
- Dual build output: ESM (`dist/esm/`) and CJS (`dist/cjs/`) with declaration maps (`dist/types/`)

## Architecture

### Quote Pipeline

The core pipeline flows through these functions in order:

1. **`getQuote()`** — Main entry point, orchestrates the full pipeline
2. **`prepareSimulatedQuotes()`** — Resolves PublicClient, prepares quotes with simulation mapping
3. **`prepareQuotes()`** — Fetches quotes from all providers in parallel
4. **`simulateQuote()`** — Runs onchain simulation with approval/balance checks
5. **`selectQuote()`** — Applies selection strategy (`fastest`, `bestPrice`, `estimatedGas`, `priority`, or custom)

Returns `SuccessfulSimulatedQuote | null`.

### Aggregator Adapters

Each DEX aggregator extends the base `Aggregator` class (`packages/core/lib/aggregators/index.ts`) and implements `tryFetchQuote`. The base class provides retry, backoff, deadline, and latency measurement. Current providers: 0x, Kyber, Odos, LiFi, Relay, Fabric.

### Proxy Mode

The library supports a proxy/server architecture where:
- **Server**: Uses direct providers, streams quotes via `newQuoteStream()`
- **Client**: Receives streamed quotes via `decodeQuoteStream()`, runs local simulation and selection
- Transport uses binary framed streaming for incremental results

## Testing

- Test files use `*.test.ts` / `*.test.tsx` suffix and live alongside the source code
- React tests use `happy-dom` for DOM simulation (configured in `packages/react/test-setup.ts`)
- React test utilities (mocks, constants, helpers) are in `packages/react/test/`
- Coverage is enabled by default via `bunfig.toml` (text + lcov reporters)
- When adding new features, add tests in the same directory as the module

## Commit & PR Guidelines

- Commit messages are short and descriptive; prefixes like `feat:`, `fix:`, `nit:` are common
- PRs should include: concise summary, testing notes, and links to related issues
- Breaking API changes and dependency changes require prior discussion
- If changes affect the public API, run `bun changeset` to create a changeset file before opening the PR
- Docs should be updated when APIs or behaviors change (update `site/` content)

## CI/CD Pipeline

The GitHub Actions workflows run:

1. **QA** (`qa.yml`): audit, lint, build, test — triggered on PRs and pushes to main
2. **PR** (`pr.yml`): runs QA + publishes prerelease packages via `pkg-pr-new`
3. **Release** (`release.yml`): Changesets-based versioning and NPM publishing on main
4. **Site** (`site.yml`): documentation site deployment

CI uses Bun (latest) and Node.js v24 with `--frozen-lockfile`.

## Key Files to Know

| File | Purpose |
|---|---|
| `packages/core/lib/getQuote.ts` | Main quote orchestration entry point |
| `packages/core/lib/aggregators/index.ts` | Base `Aggregator` class |
| `packages/core/lib/types.ts` | Core type definitions |
| `packages/core/lib/selectQuote.ts` | Quote selection strategies |
| `packages/core/lib/simulateQuote.ts` | Onchain simulation logic |
| `packages/core/lib/createConfig.ts` | Configuration builder (direct and proxy modes) |
| `packages/core/lib/wire/` | Streaming serialization for proxy mode |
| `packages/react/lib/context/SpandexProvider.tsx` | React context provider |
| `packages/react/lib/hooks/useQuote.ts` | Primary React hook |
| `biome.json` | Formatter and linter configuration |
| `tsconfig.base.json` | Shared TypeScript compiler options |
| `bunfig.toml` | Bun test and install configuration |
| `scripts/build-packages.ts` | Build orchestrator for workspace packages |
