# AGENTS.md

Instructions for agents working in this meta-repository and its submodules
(`front-riles`, `back-riles`, `landing-riles`).

## Règle de commit & push systématique

- À la fin de chaque tâche / prompt résolu, effectuer systématiquement un `git add`, `git commit` et `git push` sur les sous-dossiers concernés (`front-riles`, `back-riles`, `landing-riles`) ainsi que sur le dépôt principal (`riles`), afin de ne jamais laisser de code non versionné ou non poussé.

## Never leave a red CI

Every push must end with a green GitHub Actions run. Do not report a push as
done while a run is failing, pending, or unknown.

1. **Before pushing**, run the target repo's CI recipe locally. Use the exact
   commands from that repo's `.github/workflows/ci.yml` (or `npm run ci` when
   the script exists). Current recipes:
   - `riles` (meta): `npx --yes markdownlint-cli2`
   - `landing-riles`: `npm run ci` (lint + format:check + test)
   - `front-riles`: `npm run lint`, `npm run type-check`, `npm test`,
     `npm run test:rn`, `npm run format:check`
   - `back-riles`: read its `.github/workflows/ci.yml` and run the same steps.
2. **Push**, then watch the run. Find it and wait for the result:

   ```bash
   gh run list --repo loguio/<repo> --limit 1
   gh run watch <run-id> --repo loguio/<repo> --exit-status
   ```

3. **If the run fails**, fix the cause, push again, and watch the new run.
   Only stop when the latest run is green.
4. **Submodule moves**: push the submodule first, then advance and push the
   meta-repo pin. Confirm the meta-repo CI too (its `submodules` job checks the
   pins are resolvable).

## Local gotcha (Windows)

Prettier `format:check` reports false CRLF failures on a Windows checkout while
CI (Linux, LF) passes. Treat CI as the source of truth, but run
`npx prettier --write <changed files>` before pushing so the committed bytes are
LF-clean.

## UI verification via Playwright MCP (mobile headless)

After every UI or logic change, run the check through the `playwright` MCP server
(`@playwright/mcp`), configured with headless Chromium, a 390x844 mobile viewport,
in-memory profile and no captures or traces written to disk:

1. Open the app in mobile web view (390x844) and inspect the page with
   `browser_snapshot` (inline result).
2. Check console errors (`browser_console_messages`).
3. Check failed network requests with 4xx/5xx status (`browser_network_requests`).
4. Check for horizontal overflow via `browser_evaluate`
   (`document.documentElement.scrollWidth <= window.innerWidth`).
5. Fix any issue found, then re-run the verification.
6. Leave no screenshot, trace, video or snapshot file on disk: never call
   `browser_take_screenshot`, `browser_start_tracing` or any recording tool.
7. Always close the browser after each verification with `browser_close`.

## Dev servers: single, session-attached, never detached

To avoid orphaned watchers filling up swap:

- Before starting a dev server, check whether one is already listening and reuse
  it: `ss -ltnp` and `pgrep -af 'nest start --watch|expo start|metro|vite'`.
- Never launch a dev server with `nohup`, `&`, `setsid` or `disown`
  (e.g. `nohup npm run start:dev ... &`). Start **one** server at a time in a
  shell tracked by the OpenCode session, in the foreground when possible.
- Explicitly stop the server and all its children when done (kill its process
  group), then confirm with `pgrep -af ...` that no `nest start --watch`,
  `expo start` or `metro` process remains.
- Do not re-run `npm run start:dev` or `npm run web` "just to check" while a
  server is already listening; never stack watchers.
- After a Playwright MCP check, call `browser_close` before stopping the server.
- For an intentional detached launch over SSH (testing from a phone), use
  `~/.local/bin/riles-dev back` or `~/.local/bin/riles-dev web`: a single
  pidfile-tracked instance, exposed on the LAN (`--host lan` for web), with
  `riles-dev status` and `riles-dev stop` to inspect/stop it. Never start a
  second server alongside it.
