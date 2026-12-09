# Agent instructions

Obsidian plugin (desktop only, pre-release) that shows only the tasks that fit today's energy budget.
It reads a capacity level from the daily note frontmatter and filters tasks by their inline `[cost::N]`.

## Layout

- `src/main.ts`: plugin source.
- `manifest.json`, `versions.json`: Obsidian plugin metadata.
- `esbuild.config.mjs`: bundles `src/main.ts` into `main.js`.
- `biome.json`, `tsconfig.json`: lint, format and type settings.

## Commands

```fish
pnpm install --frozen-lockfile
pnpm run check    # biome check src
pnpm run build    # tsc -noEmit, then esbuild production bundle
pnpm run dev      # esbuild development bundle
```

## Rules

- Node 26, pnpm pinned through `packageManager` in `package.json`, Biome for lint and format. No ESLint or Prettier.
- English only. Use plain hyphens, not em dashes or en dashes.
- Commits use `type(scope): Subject`, type one of `feat fix docs ci chore refactor test security perf` (`security`, never `sec`). Subject capitalized, no trailing period, about 50 to 72 characters. Never bypass hooks.
- Shell examples use fish syntax.
- Keep the v1 scope in `README.md` and the security boundaries in `CONTRIBUTING.md`: no network requests, no HTML string injection, no new runtime dependencies.

## Obsidian plugin specifics

- `main.js` is build output and is git-ignored. Never commit it.
- `versions.json` maps each plugin version to its `minAppVersion`. When `version` in `manifest.json` changes, add the matching entry to `versions.json` (and keep `package.json` version in step).

## Model routing

- Bulk mechanical work (reading many files, classification, summaries, first drafts) goes to a local model when one is available. Design decisions and the final review stay with the strongest available model and a human reviewer.
- Optional local helpers, not required for contributors: `ask-local` (one local model call over files or stdin), `quorum` (several local models answer one design question, a chair summarizes), `pair` (an independent second reader for a brief). They are personal scripts of the maintainer and are not part of this repository. Without them, do the work directly.
- Local model output is a draft: spot-check it against the source and never present it as verified.
