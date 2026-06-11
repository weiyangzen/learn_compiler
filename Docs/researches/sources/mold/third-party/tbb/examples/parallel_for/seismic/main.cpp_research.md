# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/main.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/main.cpp`
Purpose: entry point handling CLI parsing, GUI-vs-console startup, serial/parallel execution loops, timing, and summary reporting. Important symbols/config: global `Universe u`, `RunOptions`, `ParseCommandLine`, `SeismicVideo video`, console-mode loop over thread ranges with `global_control`, measurement batches, and relative-error reporting. Dependencies/integration: uses oneTBB timing/control, common CLI and measurement utilities, `seismic_video.hpp`, and `universe.hpp`. Risks/study notes: `rel_error` is uninitialized if only serial mode runs; GUI mode ignores some CLI iteration semantics and delegates to the video loop.
