# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/plugin/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/plugin/BUILD.gn`
Builds `clangTidyPlugin`, a plugin-hosted version of clang-tidy checks. It links core tidy plus `all-checks`, then exposes `ClangTidyPlugin.cpp`. Risk is plugin loading/support differences from the main `clang-tidy` executable.
