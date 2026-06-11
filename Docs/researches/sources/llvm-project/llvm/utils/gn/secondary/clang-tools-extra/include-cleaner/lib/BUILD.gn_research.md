# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/include-cleaner/lib/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/include-cleaner/lib/BUILD.gn`
Builds `clangIncludeCleaner`, the reusable include-cleaner library. Sources cover analysis, header discovery, symbol location, reports, include spelling, records, and AST walking; deps align with tooling/core/inclusions/stdlib. This library is shared by clangd and tidy; risk is duplicated policy if higher layers wrap it inconsistently.
