# Research: sources/mold/third-party/tbb/cmake/compilers/IntelLLVM.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/IntelLLVM.cmake`
Compiler profile for Intel’s LLVM-based toolchain. Windows reuses `MSVC.cmake`; other platforms reuse `Clang.cmake` and then add `-ipo`, `-static-intel`, `--exclude-libs,ALL`, and Intel OpenMP settings. Risk is mixed semantic inheritance: it looks like Clang but deliberately changes link/runtime behavior.
