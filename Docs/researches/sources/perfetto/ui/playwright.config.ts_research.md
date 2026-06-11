# Research: sources/perfetto/ui/playwright.config.ts

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/playwright.config.ts`
- Purpose: Playwright configuration for UI screenshot/end-to-end testing against the local dev server.
- Important configuration: `testDir: './src'`, snapshots under `../test/data/ui-screenshots`, HTML report under `${OUT_DIR}/ui-test-artifacts`, Chromium-only project with rendering-stability flags, `webServer.command` running `./run-dev-server --no-build --no-depscheck`.
- Dependencies/integration: assumes a prepared `out/ui`-style build tree and dev server on `127.0.0.1:10000`; rebaseline mode is detected via `--update-snapshots`.
- Risks/study notes: snapshot tolerances differ for CI vs rebaseline; `reuseExistingServer: true` can mask stale-server issues; correctness depends on rendering determinism from the custom Chromium launch args.
