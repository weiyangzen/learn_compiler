# Research: sources/perfetto/src/profiling/common/proc_cmdline_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_cmdline_unittest.cc`
- Purpose: tests cmdline parsing and matching edge cases.
- Important symbols/tests: covers plain names, absolute paths with args, processes that rewrite spaces instead of NULs, empty/degenerate cmdlines, and absolute-vs-relative glob semantics.
- Dependencies/integration: codifies the intended distinction between full-path patterns and basename patterns.
- Risks/study notes: test expectations show that `"./top"` matches `"top"` but not `"./top"` because relative-path matching still uses basename mode unless pattern starts with `/`.
