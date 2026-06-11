# Research: sources/mold/third-party/tbb/cmake/compilers/AppleClang.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/AppleClang.cmake`
AppleClang-specific compile/link policy: exported-symbol list naming, warning levels, `_XOPEN_SOURCE`, optional depfile flag, conditional removal of `-Werror`, x86_64 `-mrtm`/`-mwaitpkg`, file-prefix trimming, and `tbbmalloc` no-rtti/no-exceptions flags. It plugs into the root CMake compiler-selection path. Risk comes from version- and architecture-gated flags that may drift with Apple toolchains.
