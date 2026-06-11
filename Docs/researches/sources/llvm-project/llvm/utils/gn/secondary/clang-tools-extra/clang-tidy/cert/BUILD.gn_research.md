# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/cert/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/cert/BUILD.gn`
Builds the `clangTidyCERTModule`, which appears mostly as a module/alias pack over other tidy modules. It depends on `google`, `misc`, `performance`, and `readability`, with only `CERTTidyModule.cpp` visible. Risk is policy composition hidden behind cross-module dependencies.
