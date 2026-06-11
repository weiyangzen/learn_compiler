# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/BUILD.gn`
Builds `clangDaemon`, the main clangd library, while generating `Features.inc` and a decision-forest completion model. Important feature flags are `CLANGD_DECISION_FOREST`, `CLANGD_ENABLE_REMOTE=0`, `CLANGD_TIDY_CHECKS=1`, `CLANGD_MALLOC_TRIM=1`, and optional XPC; source coverage spans LSP, indexing, completion, config, preambles, refactors, and background indexing. Risk is very high integration complexity and generated-code dependency.
