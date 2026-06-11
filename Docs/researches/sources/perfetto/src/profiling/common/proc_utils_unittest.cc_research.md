# Research: sources/perfetto/src/profiling/common/proc_utils_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_utils_unittest.cc`
- Purpose: unit tests for old cmdline normalization, PID enumeration, RSS/swap parsing, and UID parsing.
- Important symbols/tests: checks `NormalizeCmdLine` on path/`@`/slash/NUL edge cases, `FindAllProfilablePids` via forked child, and parsers for `RssAnon`/`VmSwap` and `Uid:` lines.
- Dependencies/integration: validates helper behavior against actual `/proc`-like data snippets and a real temporary child process.
- Risks/study notes: tests demonstrate that malformed status strings produce `std::nullopt`, and that normalization failure is reported as `-1` when no NUL terminator is found.
