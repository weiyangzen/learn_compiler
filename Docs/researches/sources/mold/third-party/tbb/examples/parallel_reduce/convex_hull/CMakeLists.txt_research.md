# Research: sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/CMakeLists.txt`
- Purpose: Builds both benchmark and sample convex-hull executables plus associated run targets.
- Key symbols/configuration: Targets `convex_hull_bench` and `convex_hull_sample`, aggregate custom target `convex_hull`, light/perf args.
- Dependencies/integration: Common CMake helper usage; both binaries link the same TBB/thread libraries.
- Risks/study notes: Two `project()` calls in one file are unusual but tolerated here.
