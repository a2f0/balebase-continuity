# Repository guidance

Resolve the GitHub repository with `gh repo view --json nameWithOwner`. Work on
a feature branch, use conventional commits, and preserve unrelated edits. Never
force-push, rebase, or add attribution footers; open GitHub issues only when
requested. See [development guidance](docs/development.md) for setup, hooks,
and [module layering](docs/development.md#module-layering).

## Validation

- `bun run check:fast`: static checks (Biome, ls-lint, Markdown, ShellCheck,
  `agents:check`, `lint:skills`, binaries, Knip, TypeScript).
- `bun run check`: `check:fast`, tests, `canon:check`, `genesis:check`, and
  `site:build`.
- `bun run canon:check` (continuity and image status) and
  `bun run genesis:check` (<1 s deterministic re-render) also run in the push
  gate; tests and `site:build` run in CI only.

## Output capture

Run noisy finite commands via `bun run agent:run --label <name> -- <cmd>` and
inspect `bun run agent:logs <log>` for warnings. Run `check`/`check:fast` (run
groups), reviews, and `site:dev` (server) directly.

## Disk space

Never stop or ask on low disk or `ENOSPC`: proactively before heavy
builds/tests run `bun run agent-tool space --ensure 20 --apply` (else
`space-cleanup`).

## Canon, images, and binaries

- `canon/` is truth: edit facts there, run `bun run genesis`, and commit both
  together. Never hand-edit `genesis/`; CI re-renders on Linux and macOS.
- Derive, don't store (`src/canon/derive.ts`). IDs are permanent (Balebase keys
  on them). Keep `src/render/` and `src/genesis/` deterministic (no system
  fonts, clocks, or unseeded randomness).
- Everything is fictional (Cascadia): 555-01XX phones, RFC 2606 domains, and
  `00`-prefixed EINs; no real brands or people.
- `src/export/seedTypes.ts` ([Balebase integration](docs/balebase.md)) is the
  seed contract; bump `schemaVersion` when removing a field or changing its
  meaning.
- Make/replace photos with the project-owned `image-fidelity` skill (kept byte
  for byte in `.agents/skills` and `.claude/skills`, checked by
  `bun run lint:skills`). Images are JPEGs ≤3 MiB and ≤1536 px on the long
  edge.
- Committed binaries must match `binaries.allow` in `agent-tool.json` (checked
  against `HEAD`/base; never widen to pass a refusal — ask the user and ship
  new paths in a prior PR).

## Tooling and shipping

- Follow `ship-pr` and `update-dependencies`
  ([docs](docs/dependency-upgrades.md)); after bumping `@a2f0/agent-tool` or
  changing `permissions.executables`, run `bun run agents:sync` and update
  managed skill `ignores` in `.markdownlint-cli2.jsonc`.
- Integrate a moved base by merging the pinned base OID (never rebase), and run
  `bun run agent-tool versions prepare "$BASE_OID"` before each review.
- Merge with `node_modules/.bin/agent-tool pr merge "" <head> main` directly
  (`bun run` drops empty args); never `gh pr merge`. Run `bun run hooks:install`
  after resetting to `main`.
- After merging changes to `genesis/`, `src/site/`, `site/`, `assets/brand/`,
  `agent-tool.json`'s `images`, or `wrangler.jsonc`, deploy the gallery from
  reset `main` per [docs/deployment.md](docs/deployment.md).
