# Research: sources/perfetto/src/base/watchdog_posix.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/watchdog_posix.cc`
- Purpose: POSIX/Linux watchdog implementation handling fatal timers plus CPU and RSS guardrails, with optional fatal-handler callback before forced abort.
- Important symbols/config: `Watchdog::Start`, `CreateFatalTimer`, `SerializeLogsAndKillThread`, `ReadProcStat`, `CheckMemory_Locked`, `CheckCpu_Locked`, and `WindowedInterval`; enabled only with `PERFETTO_WATCHDOG`.
- Dependencies/integration: uses `timerfd`, `/proc/self/stat`, `poll`, crash keys, process/thread time helpers, `TaskRunner` for fatal-handler posting, and `IsSyncMemoryTaggingEnabled()` to suppress memory-guardrail kills under sync MTE.
- Risks/study notes: heavily Linux-centric despite file name saying “posix”; non-Linux paths mostly no-op. Correctness depends on timerfd rearming, stable `/proc/self/stat` parsing, and signal delivery with `tgkill`. Fatal handler is one-shot and followed by a grace-period fail-safe abort.
