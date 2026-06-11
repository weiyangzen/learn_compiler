# Research: sources/perfetto/src/perfetto_cmd/bugreport_path.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/bugreport_path.h`
- Purpose: tiny inline path helper for bugreport trace cloning/saving.
- Important symbols: `GetBugreportTraceDir()` and `GetBugreportTracePath()`. Android platform builds use `/data/misc/perfetto-traces/bugreport`; non-Android falls back to `base::GetSysTempDir()` for tests only.
- Dependencies/integration: gated by `PERFETTO_BUILDFLAG(PERFETTO_OS_ANDROID)` and `PERFETTO_ANDROID_BUILD`; used by `perfetto_cmd` bugreport flows.
- Risks/study notes: non-Android path semantics are test-only and should not be treated as production behavior; callers implicitly rely on string concatenation and fixed filename `systrace.pftrace`.
