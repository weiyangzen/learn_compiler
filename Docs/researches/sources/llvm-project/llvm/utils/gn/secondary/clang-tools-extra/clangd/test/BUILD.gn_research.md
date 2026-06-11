# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/test/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/test/BUILD.gn`
Defines clangd lit-site config generation, test prerequisites, and `check-clangd`. Important flags include `CLANGD_BUILD_DEXP=1`, `CLANGD_ENABLE_REMOTE=0`, optional XPC, zlib toggles, and the special two-directory lit invocation because clangd unit-test configs live outside the usual layout. Risk is test-harness divergence from other LLVM projects.
