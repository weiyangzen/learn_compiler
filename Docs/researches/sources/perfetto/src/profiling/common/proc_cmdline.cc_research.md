# Research: sources/perfetto/src/profiling/common/proc_cmdline.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_cmdline.cc`
- Purpose: robust `/proc/<pid>/cmdline` reader and glob matcher with explicit handling of malformed kernel/userspace cmdlines.
- Important symbols: `ReadProcCmdlineForPID`, `FindBinaryName`, `MatchGlobPattern`. Matching uses full cmdline when pattern begins with `/`, otherwise binary-name-only matching.
- Dependencies/integration: uses `base::OpenFile`, direct `read`, `memchr`/`memrchr`, and `fnmatch`; newer profiler code can use this instead of older normalization logic.
- Risks/study notes: deliberately best-effort: malformed or rewritten cmdlines still produce empty or degraded strings instead of early hard failures. Read size is capped at 511 bytes, so long cmdlines truncate and matching semantics degrade accordingly.
