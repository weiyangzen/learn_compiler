# Research: sources/perfetto/src/profiling/common/proc_utils.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_utils.cc`
- Purpose: older profiling process helpers for `/proc` enumeration, status parsing, cmdline normalization, and PID filtering.
- Important symbols: `ReadStatus`, `GetRssAnonAndSwap`, `RemoveUnderAnonThreshold`, `GetUids`, `NormalizeCmdLine`, `NormalizeCmdlines`, `GetCmdlineForPID`, `FindAllProfilablePids`, `FindPidsForCmdlines`, and glob-aware bridge `FindPidsForCmdlinePatterns`.
- Dependencies/integration: used by profilers and guardrails; partially delegates to newer `proc_cmdline` for pattern matching while keeping older exact-normalized-cmdline flows.
- Risks/study notes: normalization strips path and anything after `@` in argv0, which intentionally collapses Android service version suffixes but can also erase meaningful distinctions. Error handling is mixed best-effort/logging rather than strongly typed.
