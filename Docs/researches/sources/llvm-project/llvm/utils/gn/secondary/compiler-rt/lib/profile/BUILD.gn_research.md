# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/profile/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/profile/BUILD.gn`
Builds the compiler-rt profiling runtime as a `static_library("profile")`, with output naming keyed off `current_os` and `crt_current_target_suffix` from `target.gni`. Important knobs are `complete_static_lib = true`, non-Windows PIC/pedantic suppression, Windows-only `/wd4221`, and non-Windows feature defines like `COMPILER_RT_HAS_UNAME`; integration-wise this packages the profiling/GCDA sources into Clang runtime layout, and the main risk is heavy OS-conditional source selection and feature defines drifting from actual platform capability.
