# Research: sources/perfetto/ui/src/core/startup_command_allowlist.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/startup_command_allowlist.ts`
- Purpose: explicit allowlist of command ids permitted to auto-run at trace startup.
- Important symbols/config: `STARTUP_COMMAND_ALLOWLIST` array and `STARTUP_COMMAND_ALLOWLIST_SET`.
- Dependencies/integration: `load_trace.ts` executes startup commands; allowlist enforcement likely happens inside command execution paths.
- Risks/study notes: only exact command ids are supported; comments indicate manual expansion over time.
