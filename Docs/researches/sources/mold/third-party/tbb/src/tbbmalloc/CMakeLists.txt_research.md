# Research: sources/mold/third-party/tbb/src/tbbmalloc/CMakeLists.txt

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/CMakeLists.txt`
Build script for `tbbmalloc`, the allocator library.

- Important symbols/configuration: builds from allocator sources plus `../tbb/itt_notify.cpp`; defines `__TBBMALLOC_BUILD`; disables direct dynamic ITT loading in static builds via `__TBB_DYNAMIC_LOAD_ENABLED=0` and `__TBB_SOURCE_DIRECTLY_INCLUDED=1`; conditionally defines `__TBB_USE_ITT_NOTIFY` on supported platforms/configurations.
- Dependencies: links `Threads::Threads` plus common TBB link flags/libs; uses C linker language despite C++ sources, which is an ABI/build choice; optional Apple framework packaging is supported.
- Integration role: wires allocator implementation, profiling hooks, symbol export control (`tbbmalloc.def` via prefix), and installation metadata into the overall TBB build.
- Risks: profiling support is excluded on several architectures/modes, so behavior differs materially by target; clearing `CMAKE_CXX_IMPLICIT_LINK_LIBRARIES` is unusual and makes explicit link configuration more important.
- Study notes: the conditional `__TBB_USE_ITT_NOTIFY` logic explains why malloc-side headers have so many no-op profiling macros.
