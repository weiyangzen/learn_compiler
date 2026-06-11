# Research: sources/mold/third-party/tbb/examples/parallel_pipeline/square/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/CMakeLists.txt`
- Purpose: Builds the `square` pipeline example and defines run/perf targets.
- Key symbols/configuration: Sources `gen_input.cpp` and `square.cpp`, links `TBB::tbb` plus threads, adds IntelLLVM/MSVC `_CRT_SECURE_NO_WARNINGS`.
- Dependencies/integration: Reuses shared example CMake macros and passes predefined perf args.
- Risks/study notes: CLI perf args imply the sample expects existing/generated files and optional silent mode.
