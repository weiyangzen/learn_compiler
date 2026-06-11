# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/enable.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/enable.gni`
Declares the GN arg `clang_tidy_enable_static_analyzer = true`. This is the primary feature gate for building static-analyzer-backed tidy functionality. Study it because many downstream targets branch on this single toggle.
