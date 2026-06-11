# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-include-fixer/plugin/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-include-fixer/plugin/BUILD.gn`
Builds `clangIncludeFixerPlugin`, a plugin-flavored static library. It depends on frontend/parse/sema plus `pthread`, so it is intended for compiler/plugin embedding rather than only standalone tooling. Risk is plugin loading/support gaps in the GN build.
