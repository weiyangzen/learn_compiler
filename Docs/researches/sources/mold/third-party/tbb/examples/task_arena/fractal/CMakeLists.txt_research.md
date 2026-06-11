# Research: sources/mold/third-party/tbb/examples/task_arena/fractal/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_arena/fractal/CMakeLists.txt`
- Purpose: Builds the `fractal` task-arena example with GUI support and run/perf/light targets.
- Key symbols/configuration: Adds `../../common/gui` subdirectory, links `UI_LIB_fractal`, and configures CLI args like `auto`, frame count, and iteration count.
- Dependencies/integration: Depends on shared GUI support in addition to TBB.
- Risks/study notes: GUI linkage makes this sample less standalone than console-only examples.
