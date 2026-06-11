# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/unittests/libclang/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/unittests/libclang/BUILD.gn`
Builds `libclangTests`. It links only against `//clang/tools/libclang`, with macOS adding an `rpath` to find the dylib. Study it as ABI/API-level regression coverage for libclang.
