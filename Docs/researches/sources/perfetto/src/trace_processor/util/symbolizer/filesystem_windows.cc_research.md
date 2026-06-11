# Research: sources/perfetto/src/trace_processor/util/symbolizer/filesystem_windows.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem_windows.cc`
Purpose: Windows directory walker for recursive file discovery.

Important symbols/configuration: uses `FindFirstFileA`/`FindNextFileA`, accumulates child directories, computes 64-bit file sizes with `ULARGE_INTEGER`, and recursively calls `WalkDirectories(sub_dirs, fn)`.

Dependencies/integration: Windows-only counterpart to the POSIX walker.

Risks/study notes: recursion ignores the return value of nested `WalkDirectories`; top-level always returns `true` once started. `FindClose(fh)` is called even if `fh == INVALID_HANDLE_VALUE`, which is questionable API usage.
