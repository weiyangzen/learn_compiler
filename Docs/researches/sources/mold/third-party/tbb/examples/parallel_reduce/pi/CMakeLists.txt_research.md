# Research: sources/mold/third-party/tbb/examples/parallel_reduce/pi/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/CMakeLists.txt`
- Purpose: Builds the `pi` reduction example and its run/perf targets.
- Key symbols/configuration: Sources `main.cpp` and `pi.cpp`, links TBB and thread libs, perf args use `auto 100000000000`.
- Dependencies/integration: Standard shared example CMake setup.
- Risks/study notes: Very small build file; performance target intentionally stresses large interval counts.
