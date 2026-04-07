# AGENTS.md

## Cursor Cloud specific instructions

This is a **pnpm workspace monorepo** of TypeScript/React library packages (no running servers or databases). All testing uses Vitest with jsdom — no external services are required.

### Prerequisites

- **Node.js >= 20.19.0** (v22.x pre-installed in Cloud Agent VMs)
- **pnpm 10.x** (v10.28.2 pre-installed; `preinstall` script enforces pnpm-only)

### Key commands

All commands are defined in root `package.json` — see `README.md` "Available Scripts" for the full list:

| Task | Command |
|------|---------|
| Install deps | `pnpm install` |
| Build all | `pnpm build` |
| Test all | `pnpm test` |
| Lint | `pnpm lint` |
| Type check | `pnpm typecheck` |
| Format check | `pnpm format:check` |

### Gotchas

- **Build before test**: Cross-package tests depend on built outputs. Always run `pnpm build` after a fresh install or after changing internal package APIs.
- **Ignored build scripts warning**: `pnpm install` will warn about ignored build scripts (e.g., `esbuild`, `secp256k1`). This is expected and does not affect functionality — do NOT run `pnpm approve-builds` interactively.
- **Midnight sourcemaps**: The `postinstall` script automatically removes 89+ sourcemap files from patched Midnight SDK packages. This is normal.
- **Husky `prepare` deprecation warning**: `husky install` emits a deprecation notice during `postinstall`. This is cosmetic and does not affect hook functionality.
- **Commit hooks**: Pre-commit runs `lint-staged` (Prettier + ESLint). Pre-push runs `pnpm fix-all`, `pnpm lint:adapters`, `pnpm typecheck`, and `pnpm test`. Set `CI=true` to skip commitlint validation in commit-msg hook.
- **adapter-stellar skipped test**: One test file in `adapter-stellar` is consistently skipped — this is intentional, not a failure.
