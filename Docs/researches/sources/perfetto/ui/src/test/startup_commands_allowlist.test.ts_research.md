# Research: sources/perfetto/ui/src/test/startup_commands_allowlist.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/startup_commands_allowlist.test.ts`
- Purpose: Data-driven validation that every startup-allowlisted command has a corresponding executable UI test, plus screenshot execution coverage for each command.
- Important symbols/config: `STARTUP_COMMAND_ALLOWLIST`, `COMMAND_TEST_CASES`, `before`/`after` hooks serialized through `page.evaluate`, `pth.runCommand`, `pth.disableOmniboxPrompt`, `pth.scheduleFullRedraw`.
- Dependencies/integration/risk: Strong integration between command registry, workspace APIs, query engine, and command side effects. Main risk is maintenance drift: allowlist/test-case mismatch, shared screenshot name `after.png`, and reliance on browser-context access to `self.app.trace.workspaces` and query engine results.
