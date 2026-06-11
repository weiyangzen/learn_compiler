# Research: sources/perfetto/ui/src/core/command_manager.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/command_manager.ts`
- Purpose: command registry/executor with typed startup-command schemas and macro support.
- Important symbols: Zod schemas `commandInvocationSchema`, `commandInvocationArraySchema`, and `macroSchema`; `StartupCommandNotAllowedError`; `parseUrlCommands`; `CommandManagerImpl` with `registerCommand`, `runCommand`, `registerMacro`, and startup allowlist enforcement.
- Dependencies/integration: uses `Registry`, `OmniboxManagerImpl`, `raf`, `STARTUP_COMMAND_ALLOWLIST_SET`, and `DisposableStack`.
- Risks/study notes: startup allowlist blocks only while `isExecutingStartupCommands` is set; macros bypass allowlist as registered macro IDs; `runCommand` schedules redraw after promise settlement but does not catch command exceptions.
