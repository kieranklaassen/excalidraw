# AGENTS.md

See `CLAUDE.md` for project structure and `.github/copilot-instructions.md` for coding standards. Standard commands live in the root `package.json` `scripts` block.

## Cursor Cloud specific instructions

Excalidraw is a frontend-only Yarn (v1) workspaces monorepo. There is **no backend to run**: the editor lives in `packages/*` and the web app (excalidraw.com) lives in `excalidraw-app/`. Real-time collaboration relies on external Firebase/socket.io services, but these are optional — the whiteboard works fully offline (local-first), so no services or secrets are required to develop, test, or run the app.

### Running the app

- `yarn start` (from repo root) runs the Vite dev server for `excalidraw-app`, served on **http://localhost:3001/** (not 3000). It auto-runs `yarn install` first. The terminal also prints `[ESLint] Found 0 error` / `[TypeScript] Found 0 errors` lines from `vite-plugin-checker`; these are status output from the checker plugin and are not failures.

### Lint / test / build / typecheck

- Standard commands are in the root `package.json`. Key ones: `yarn test:typecheck` (tsc), `yarn test:code` (eslint), `yarn test:other` (prettier check), `yarn test:app --watch=false` (vitest), `yarn build` (production build of the app).
- Tests use vitest + jsdom and run the full suite (~100 files, ~1400 tests) in roughly 1–2 minutes.
- `Error JSON parsing firebase config. Supplied value: undefined` appears during tests/startup — this is expected because no Firebase env vars are set, and does not affect tests or local (non-collaborative) usage.

### Notes

- Node 20.x is what CI uses; any Node >= 18 works (the VM's Node 22 is fine).
- A `WARNING: ... TypeScript which is not officially supported by @typescript-eslint` line appears at startup; it is benign.
