# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-linker-wrapper/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-linker-wrapper/BUILD.gn`
Builds `clang-linker-wrapper` with generated `LinkerWrapperOpts`. Deps are LLVM-heavy: analysis, bitcode, IR, LTO, passes, plugins, targets, object/MC support, and Clang `Basic`. Study it as a post-link/device-link orchestration tool with strong ABI/toolchain relevance.
