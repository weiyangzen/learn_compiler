# Research: sources/mold/third-party/mimalloc/CMakeLists.txt

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/CMakeLists.txt`
Primary build system for mimalloc, covering option processing, architecture detection, compiler/link flags, install layout, pkg-config generation, tests, and shared/static/object library targets. Important configuration surface is large: allocator behavior (`MI_SECURE`, `MI_OVERRIDE`, `MI_GUARDED`, `MI_NO_PADDING`, `MI_WIN_USE_FIXED_TLS`, etc.), build products (`MI_BUILD_SHARED/STATIC/OBJECT/TESTS`), sanitizer/Valgrind knobs, platform-specific override logic, and version naming from `cmake/mimalloc-config-version.cmake`. Dependencies include CMake modules (`CheckLinkerFlag`, `CheckIncludeFiles`, `GNUInstallDirs`), source lists under `src/`, optional Git metadata, and system libraries like `pthread`, `rt`, `atomic`, or Windows libs. Integration role is the authoritative build/packaging policy for all consumers; main risks are option interaction complexity, cross-platform branching, deprecated knobs kept for compatibility, and ABI-affecting defines that change exported behavior and override mode.
