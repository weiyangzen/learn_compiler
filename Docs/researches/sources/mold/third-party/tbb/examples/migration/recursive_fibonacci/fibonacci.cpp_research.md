# Research: sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci.cpp`
Purpose: benchmark harness comparing two task-emulation styles for recursive Fibonacci. Important symbols/config: globals `cutoff` and `testing_enabled`; `measure()` returns `(result, average_ms)` over repeated trials; `main()` parses positional CLI values for `N`, cutoff, iteration count, and optional testing flag, then runs `fibonacci_two_tasks` and `fibonacci_single_task`. Dependencies/integration: includes the two implementation headers, STL timing/numeric helpers. Risks/study notes: average uses integer accumulation/division; no result cross-check between implementations; global config is shared by both variants.
