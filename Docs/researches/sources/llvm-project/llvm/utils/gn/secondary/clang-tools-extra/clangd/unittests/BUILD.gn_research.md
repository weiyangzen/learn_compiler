# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/unittests/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/unittests/BUILD.gn`
Builds `ClangdTests` and generates a separate decision-forest runtime test model. The test list is very broad: LSP, indexing, config, completion, support, and tweak suites; include dirs explicitly pull generated feature headers and decision-forest headers. Risk is heavy dependence on generated artifacts and internal directory layout.
