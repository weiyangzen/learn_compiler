# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/portability/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/portability/BUILD.gn`
Builds the `clangTidyPortabilityModule`. Checks focus on portability hazards such as `pragma once`, assembler use, system includes, SIMD intrinsics, allocator oddities, and template virtual members. Dependency on `TargetParser` is notable because portability decisions are target-aware.
