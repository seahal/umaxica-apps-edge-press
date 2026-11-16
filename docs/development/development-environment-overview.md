# Edge development environment overview

Edge has no development container and no Podman Compose setup. Both were removed on
2026-11-16. Work runs directly on the developer's machine.

## Toolchain

mise installs Node.js and pnpm from `mise.toml` ([ADR 030](../../adr/030-use-mise.md)); no
other version manager and no pnpm self-download are used. `package.json` keeps
`packageManager` for CI and `engines.node` for `engine-strict`, both matching `mise.toml`.
Shell environment variables come from direnv (`.envrc`, [ADR 029](../../adr/029-use-direnv.md)).
Use `pnpm` directly; npm, npx, yarn and Bun are not used.

```bash
mise install
pnpm install
pnpm run check
```

Each deployment unit starts on its own with `pnpm --dir <unit> run dev`.

## What has no replacement yet

- **Cloudflare Tunnel connector.** It ran as a Compose service. No supported way to run
  the Edge-owned connector is defined now; the former setup is described in
  [cloudflare-tunnel-development.md](../operations/cloudflare-tunnel-development.md).
- **Local Rails transport.** The direct transport to a local Rails is still selected by
  `EDGE_LOCAL_RAILS_ENABLED` together with `EDGE_LOCAL_NODE_RUNTIME`. Nothing exports
  `EDGE_LOCAL_RAILS_ENABLED` for you any more; export it in your shell when a local Rails
  is reachable.

Credentials are covered in
[credential-and-secret-management.md](credential-and-secret-management.md), GitHub access
in [git-and-github-access.md](git-and-github-access.md), and Wrangler login in
[wrangler-authentication.md](wrangler-authentication.md). The runtime and network
architecture is in [cloudflare-development-network.md](cloudflare-development-network.md).
