# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/runtimes.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/runtimes.gni`
Defines `clang_enable_per_target_runtime_dir` and derives `runtimes_dir` from either the target triple or a flat `lib` directory. This is packaging/layout logic for runtime libraries rather than code compilation. Risk is install/layout mismatch across targets.
