# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/android/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/android/BUILD.gn`
Builds the `clangTidyAndroidModule`. Most checks target `O_CLOEXEC` and related Android/Linux API misuse patterns, plus temp-failure retry handling. Study it as a syscall/API-policy module with mostly lex/AST-level logic.
