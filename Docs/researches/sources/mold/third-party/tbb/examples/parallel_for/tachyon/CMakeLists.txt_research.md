# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/CMakeLists.txt`
Purpose: builds the `tachyon` ray-tracing example from many source files plus a selectable tracer implementation. Important config: `TACHYON_VERSION` cache variable picks `src/trace.${TACHYON_VERSION}.cpp`; GUI subdir is linked; MSVC+IntelLLVM adds `_CRT_SECURE_NO_WARNINGS`; run/perf/light targets point at scene files in `dat/`. Dependencies/integration: standard shared example packaging with a large source list. Risks/study notes: this is build-system glue only, but `TACHYON_VERSION` changes which tracing backend is compiled.
