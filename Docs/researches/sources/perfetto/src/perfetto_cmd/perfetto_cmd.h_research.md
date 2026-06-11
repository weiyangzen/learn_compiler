# Research: sources/perfetto/src/perfetto_cmd/perfetto_cmd.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd.h`
- Purpose: declares `PerfettoCmd` and its state machine as a `Consumer` implementation.
- Important symbols: public two-phase API (`ParseCmdlineAndMaybeDaemonize`, `ConnectToServiceRunAndMaybeNotify`), IPC callbacks, bugreport/clone helpers, `WaitStatus`, and Android-only reporting helpers. Member state tracks output stream, trace config, attach/detach/clone mode, background wait, statsd logging, and snapshot threads.
- Dependencies/integration: ties together base task runner abstractions, IPC consumer client, trace config, packet writer, and Android stats atoms. `friend class PerfettoCmdlineUnitTest` exposes internal state to tests.
- Risks/study notes: move/copy semantics are implicit via owning members and weak pointer factory; snapshot support relies on secondary threads but keeps only one main-thread instance eligible for signal handling and clone orchestration.
