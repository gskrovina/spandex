# CLAUDE.md

Guidelines for AI assistants working in the spanDEX repository.

## Project Overview

spanDEX is an open-source DEX meta-aggregation library for token swaps. It fetches quotes from
multiple DEX aggregators, simulates them on-chain, and selects the best option. The two published
packages are `@spandex/core` and `@spandex/react`.

Repository: `withfabricxyz/spandex` on GitHub. License: MIT.

## Repository Structure

```
packages/core/          Core TypeScript library (quote fetching, simulation, selection, execution)
  lib/aggregators/      Provider adapters: 0x, Fabric, Kyber, LiFi, Odos, Relay
  lib/util/             Helpers, logger, net outputs, performance, pricing
  lib/wire/             Streaming/proxy infrastructure (serde, proxy, streams)
  lib/                  Pipeline functions: getQuote, getQuotes, getRawQuotes, prepareQuotes,
                        prepareSimulatedQuotes, simulateQuote, selectQuote, executeQuote
  test/                 Shared test utilities and fixtures
  index.ts              Public API exports

packages/react/         React hooks package (@spandex/react)
  lib/hooks/            useQuote, useQuotes
  lib/context/          SpandexProvider
  test/                 React-specific tests
  test-setup.ts         happy-dom preload for DOM tests

site/                   Vocs documentation site (deployed to Vercel)
examples/hono/          Hono server example (quote proxy)
examples/react/         React application demo
scripts/                Build tooling (build-packages.ts, clean, localqa)
.changeset/             Changesets version management config
.github/workflows/      CI: qa.yml, pr.yml, release.yml, site.yml
```

## Tech Stack

- **Language:** TypeScript (strict mode, ES2021 target, NodeNext modules)
- **Runtime/Package Manager:** Bun (workspaces, test runner, lockfile)
- **Linter/Formatter:** Biome (2-space indent, 100-char lines, double quotes, organized imports)
- **Core dependency:** viem (Ethereum interactions)
- **React package deps:** wagmi, @tanstack/react-query
- **Versioning:** Changesets (core and react are version-locked together)

## Essential Commands

```bash
bun install                          # Install all workspace dependencies
bun run build                        # Build all packages (ESM + CJS + types)
bun test                             # Run all tests (Bun test runner, coverage enabled)
bun run lint                         # Biome lint + format check
bun run lint:fix                     # Biome auto-fix across the repo
bun ./scripts/build-packages.ts core # Build a single package by name
./scripts/localqa                    # Full local QA: clean, install, lint, build, test, site build
```

## Build System

The custom build script (`scripts/build-packages.ts`) compiles each package three ways:
- `dist/esm/` - ESM output with `"type": "module"`
- `dist/cjs/` - CommonJS output with `"type": "commonjs"`
- `dist/types/` - Declaration files with declaration maps

All use TypeScript compiler targeting ES2021 with source maps enabled.

## Testing

- **Framework:** Bun's built-in test runner
- **Test files:** `*.test.ts` suffix, co-located with implementation in `packages/core/lib/`
- **React tests:** Located in `packages/react/test/`, use `happy-dom` via `test-setup.ts`
- **Coverage:** Enabled via `bunfig.toml` (text + lcov reporters)
- **CI secrets:** Tests for some aggregators require `ZEROX_API_KEY` and `ANKR_API_KEY`

Run core tests: `bun test`
Run react tests only: `cd packages/react && bun test --preload ./test-setup.ts`

## CI/CD Pipeline

- **PR workflow** (`pr.yml`): Runs QA (lint + build + test), then publishes a prerelease via `pkg-pr-new`
- **QA workflow** (`qa.yml`): Audit critical deps, Biome checks, Foundry setup, build, test
- **Release workflow** (`release.yml`): Changesets-based version bumps and NPM publishing on main
- **Site workflow** (`site.yml`): Deploys docs to Vercel

## Code Conventions

### Style
- Biome enforces all formatting. Run `bun run lint:fix` before committing.
- 2-space indentation, 100-character line width, double quotes.
- Imports are organized automatically. Unused imports are errors; unused variables are warnings.

### TypeScript
- Strict mode with `noUnusedLocals`, `noUnusedParameters`, `noUncheckedIndexedAccess`.
- `verbatimModuleSyntax` is enabled; use `import type` for type-only imports.
- No implicit any. No fallthrough in switch cases.

### Naming
- Files/functions: camelCase (`getQuote.ts`, `selectQuote`)
- Types/classes: PascalCase (`Aggregator`, `Config`, `SimulatedQuote`)
- Provider factory functions: lowercase shorthand (`fabric()`, `zeroX()`, `odos()`)

### Architecture Patterns
- Pipeline: `prepareQuotes` -> `simulateQuote` -> `selectQuote` -> `executeQuote`
- Aggregators extend the `Aggregator` base class and implement `tryFetchQuote()`
- Proxy mode separates client/server: server streams quotes, client simulates locally
- Selection strategies: `fastest`, `bestPrice`, `estimatedGas`, `priority`, or custom function

### Adding a New Aggregator
1. Create a new file in `packages/core/lib/aggregators/` implementing `Aggregator.tryFetchQuote()`
2. Export the class and factory function from the aggregator file
3. Re-export from `packages/core/index.ts`
4. Add tests alongside the implementation (`*.test.ts`)

## Commits and PRs

- Short, descriptive commit messages with prefixes: `feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `nit:`
- PRs must be focused in scope with tests/docs updated as needed
- Breaking API or dependency changes require prior discussion
- Include a changeset (`bun changeset`) for changes that affect the published API

## Changesets

Core and react packages are version-locked (fixed group in `.changeset/config.json`). When making
changes that affect the published packages:

```bash
bun changeset          # Interactive prompt to describe the change and select version bump
```

This creates a markdown file in `.changeset/` that should be committed with the PR. The release
workflow consumes these to bump versions and publish to NPM.
