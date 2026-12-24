# Dependency maintenance

Use the managed `update-dependencies` skill. Run `bun run check` before and
after upgrades: it checks types and tooling, tests behavior, and re-renders
all genesis files byte for byte. Do not regenerate tracked images merely to
make a dependency upgrade pass; a resvg or jpeg-js change that alters avatar
bytes is a real output change and ships with the regenerated `genesis/`.
Verify rendering on Linux and macOS through CI. Run `bun run agents:sync`
after changing agent-tool, and list any new managed Markdown files under
`ignores` in `.markdownlint-cli2.jsonc`.

The published package contains genesis data only. Keep run-specific
inventories and validation results in the upgrade PR.

## Markdown tooling

Markdownlint owns Markdown formatting. Biome's Markdown formatter stays
disabled because it would rewrite managed skills.

The current Markdown toolchain has one unresolved transitive advisory:
`micromark-extension-math` requires KaTeX `^0.16.0`, outside the
[prototype-pollution gadget fix](https://github.com/KaTeX/KaTeX/security/advisories/GHSA-238p-pmpm-9mq7)
in 0.18.2. Markdownlint uses math tokenization rather than KaTeX's HTML
renderer, and the gallery does not render Markdown. Revisit when the math
extension supports a fixed release; do not force a cross-minor override
without testing its rendering API.

KaTeX is a development dependency, not part of the genesis data export. Keep
reporting it in audits until the resolved graph is fixed; limited reachability
is not a clean audit.

## Wrangler

Update Wrangler with its exact Miniflare dependency as one compatibility group.
The gallery Worker is `balebase-continuity`; its hostname is managed in
Balebase's Terraform. Preserve `workers_dev`, `preview_urls`, and asset
behavior. Before adopting the group, use the proposed pinned tool for a dry
run with the production configuration and verify the real account, existing
Worker, hostname, bindings, and resource identities. A
[`wrangler deploy --dry-run`](https://developers.cloudflare.com/workers/wrangler/commands/)
only proves bundling; it cannot establish remote resource safety. If account
access or complete identity evidence is unavailable, leave the entire group
pinned and record the hold in the PR. Never use a temporary account as a
substitute. Preview and any separately authorized upload must use the same
validated `dist/` artifact; this configuration has no custom build command.
CI only checks the project and does not deploy it.

The current Wrangler and Miniflare pin `undici` 8.13.1 and `ws` 8.23.1, below
the maintainers' fixes:

- `undici` 8.14.1 fixes TLS validation bypasses, such as
  [GHSA-fgj4-8x8v-fqhm](https://github.com/nodejs/undici/security/advisories/GHSA-fgj4-8x8v-fqhm),
  cache disclosure, and denial of service.
- `ws` 8.23.2 and 8.23.4 fix denial of service, such as
  [GHSA-8862-65x6-997w](https://github.com/websockets/ws/security/advisories/GHSA-8862-65x6-997w).

`bun audit` does not report these, so check the
[undici](https://github.com/nodejs/undici/security/advisories) and
[ws](https://github.com/websockets/ws/security/advisories) advisory lists as
well before calling the graph clean. Do not override these exact dependencies
independently of the deployment group. Revisit with a Wrangler and Miniflare
release that pins fixed versions, a complete real-account preview, and the
final audit. The static gallery does not ship these Node clients, but local
development and deployment tooling still carries them.
