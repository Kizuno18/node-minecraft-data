---
name: node-minecraft-data-workflow
description: Develop, test, lint, generate typings/data, and submit clean upstream PRs for PrismarineJS/node-minecraft-data (minecraft-data). Use when editing version resolution, indexers, feature flags, generated TypeScript typings, or Mocha tests in node-minecraft-data.
---

# Node-Minecraft-Data Development & PR Workflow

`node-minecraft-data` (npm package `minecraft-data`) wraps the `minecraft-data` JSON submodule with Node.js loaders, version resolution, indexed lookups, feature checks, and generated TypeScript definitions.

## Key Entrypoints & Layout

- `index.js`, `index.d.ts`: Main loader, `toMajor` version resolution, `versionsByMinecraftVersion`, and generated TypeScript types.
- `lib/loader.js`, `lib/indexer.js`, `lib/indexes.js`, `lib/supportsFeature.js`: Data indexing and version-range feature checks.
- `data.js`, `bin/generate_data.js`: Generated static data map (`npm run generate:data`).
- `typings/generate-typings.js`, `typings/test-typings.ts`: TypeScript declaration generator and type-check harness.
- `minecraft-data/`: Git submodule containing raw PC and Bedrock JSON schemas and data (ignored by StandardJS).
- `test/load.js`, `test/bedrock.js`: Mocha tests for Java (PC) and Bedrock loading, indexing, and version handling.

## Test & Lint Commands

Run lint, type checks, and Mocha tests before committing:

```bash
npm run lint
npm run fix
npx mocha test/load.js --exit
npm run test:types
npm test
```

- `npm test` runs the full pipeline: `npm run generate:types && npm run generate:data && npm run lint && npm run test:types && mocha`.
- `npm run lint` runs `standard` (configured to ignore `minecraft-data/**/*.js`).
- `npm run prepare` regenerates `data.js` and `index.d.ts` automatically on install/pack.

## Upstream Sync & PR Branch Workflow

1. Branch cleanly from upstream `master`:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep code PRs strictly separate from submodule bumps in `minecraft-data/` and release commits (`package.json`, `doc/history.md`).
3. Verify `git diff` after running `npm test` so regenerated files (`data.js`, `index.d.ts`) are not accidentally committed unless intentionally updated.
4. Add unit tests in `test/load.js` or `test/bedrock.js` and verify `npm test` passes end-to-end.
5. Push the branch to `origin` (`Kizuno18/node-minecraft-data`) and open a PR against `PrismarineJS/node-minecraft-data` `master`.

## Repo-Specific Gotchas

- **Unknown version type prefixes & prototype pollution**: `toMajor()` in `index.js` splits strings on `_` into `type` and `version` (defaulting `type` to `'pc'`). Guard lookups with `Object.prototype.hasOwnProperty.call(data, type)` and return `null` on unknown prefixes (e.g., `unknown_1.20`, `java_1.20.4`, `toString_1.20`) instead of crashing on `data[type][version]`.
- **Self-require vs relative require in tests**: `test/load.js` mixes `require('minecraft-data')` (resolved via self-dependency) and `require('..')`. Use `require('..')` in new tests to guarantee testing the local working tree.
- **Regeneration side effects**: `npm test` executes `generate:types` and `generate:data` before Mocha. Check `git status` afterward to confirm no unintended generated diffs remain staged.
- **Submodule hygiene**: Never run `git add -A` if the `minecraft-data` submodule is dirty or out of sync; stage only your intended files.
