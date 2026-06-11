# Research: sources/perfetto/include/perfetto/ext/base/thread_checker.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/thread_checker.h`
Purpose: runtime thread-affinity checker enabled mainly in DCHECK builds. Important symbols: `ThreadChecker`, `CalledOnValidThread`, `DetachFromThread`, and macros `PERFETTO_THREAD_CHECKER`, `PERFETTO_DCHECK_THREAD`, `PERFETTO_DETACH_FROM_THREAD`. Dependencies/integration: used widely in weak pointers, timers, and task-runner-owned objects. Risks/study: in release or Chromium builds the macros can compile away, so it is a debugging aid rather than a correctness mechanism.
