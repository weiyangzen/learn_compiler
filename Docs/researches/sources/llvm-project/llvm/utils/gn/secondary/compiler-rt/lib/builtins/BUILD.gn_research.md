# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/builtins/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/builtins/BUILD.gn`
Builds compiler-rt builtins, including generated AArch64 LSE variants via many tiny `source_set`s. Important config is platform-specific output naming (`clang_rt.osx`, `ios`, `iossim`, or `clang_rt.builtins*`), `complete_static_lib`, and C/C++ flags for freestanding/pic/visibility behavior. Integration role is the base compiler runtime; risk is arch-matrix completeness and source-selection accuracy.
