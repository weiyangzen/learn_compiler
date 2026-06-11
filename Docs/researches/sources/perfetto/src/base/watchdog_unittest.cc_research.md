# Research: sources/perfetto/src/base/watchdog_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/watchdog_unittest.cc`
- Purpose: behavioral tests for watchdog timers, CPU/memory guardrails, signal-delivery targeting, and fatal-handler callback posting.
- Important symbols/config: `TestWatchdog` disables the kill fail-safe for testing; `CapturingTaskRunner` records posted fatal-handler tasks; several `EXPECT_DEATH` tests assert actual crash paths.
- Dependencies/integration: uses `PagedMemory`, `TaskRunner`, thread utils, signals, and the public watchdog API.
- Risks/study notes: tests intentionally manipulate process-global `SIGABRT` handlers and rely on timing. `FatalHandlerRunsBeforeKill` documents new integration behavior: handler is posted once before kill escalation.
