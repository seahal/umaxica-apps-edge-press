# Edge Press

Press owns twelve TanStack Start Workers in `{app,com,org}/{docs,help,info,news}`.
Before editing a unit, open its `AGENTS.md`. The publishing-cell invariant requires coordinated
edits to shared unit sources and tests. Each cell owns its explicit publishing configuration.

## Toolchain and verification

- Run pnpm from the workspace root. Use the Node and pnpm versions pinned in `package.json`,
  install with `pnpm install`, and keep `pnpm-lock.yaml` as the sole lockfile.
- For a unit, use `pnpm --dir <unit> run <script>`. Root `pnpm run check` runs static checks and
  unit tests. Use `pnpm run format:check` and `pnpm run lint:check` for read-only checks.
  `pnpm run typecheck` checks TypeScript. See root `package.json` for architecture, dependency,
  spelling and Worker checks.
- Put internal logic and injected-binding assertions in the unit's Vitest suite under `test/`.
  Use Hurl in `api/` against a real server for status, headers, cookies, redirects and bodies
  (`pnpm run test:api`). Use Playwright in `e2e/` for rendering and accessibility
  (`pnpm run test:e2e`).
- Run `pnpm run build` for production bundles, then `pnpm run check:size` to verify size budgets.

## Deployment and implementation

- Keep Worker names, routes, bindings, rate-limit namespaces, secrets and Wrangler environments
  stable during maintenance. Vite builds the bundle and production runs on Cloudflare Workers.
- Each unit owns its tool configuration. Keep root configuration scoped to repository files.
  Before introducing a suppression, read `docs/development/static-analysis-and-hygiene.md`.
- Use the Cookie Store API for browser cookies. Use Tailwind CSS v4 with a stylesheet and theme
  owned by each unit. Keep module initialization side-effect-light and have callers wire I/O
  and mutation explicitly.
- Import test helpers from `vitest`. Use `app.request()` only for a case a real client cannot
  produce and explain why beside the test. Avoid duplicate assertions across test layers.
- Read `docs/development/browser-cookie-access.md` before writing browser cookie code.
  Keep `src/routeTree.gen.ts` committed and Wrangler-generated environment types untracked.
- Use unit-local type, lint, format, Vitest and Knip configuration without shared extends.
  Keep CSS Modules, CSS-in-JS, static style attributes, Tailwind config files and `@apply` out of units.
- Use the typed request-boundary emitter in `src/lib/request-log.ts`. Keep log values numeric
  or from fixed unions. Never log free text, secrets, bodies, cookies, hostnames or user identifiers.
- Load build plugins lazily so Vite Plus format and lint can run independently.

## Evidence

When retaining a check, record the actual command, result and useful identifiers in flat
`evidence/YYYY-MM-DD-<topic>.md` with a lowercase hyphenated topic. Summarize large output.
For a blocked check, record what was observed and why it stopped.

<!-- intent-skills:start -->

## Skill Loading

Use the repository's installed Intent. If it is unavailable, report the missing dependency instead of downloading a replacement. Before a substantial edit, run `pnpm exec intent list` from the workspace root. Load a matching listed skill with `pnpm exec intent load <package>#<skill>` and follow its `SKILL.md`. For a monorepo change, check from the workspace root and prefer the most specific local skill.

<!-- intent-skills:end -->
