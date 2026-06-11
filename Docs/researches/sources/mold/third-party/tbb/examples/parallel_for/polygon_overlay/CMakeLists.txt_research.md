# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/CMakeLists.txt`
Purpose: builds `polygon_overlay` plus GUI support. Important config: shared settings enable both `tbb` and `tbbmalloc`, target sources include video/UI and overlay logic, GUI subdirectory is added, MSVC gets `-DNOMINMAX`, run/light-test targets are defined. Dependencies/integration: ties the example to the shared GUI library `UI_LIB_polygon_overlay`. Risks/study notes: allocator choice matters because code can switch between scalable allocator and `malloc` at runtime.
