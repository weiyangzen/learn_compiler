# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/modernize/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/modernize/BUILD.gn`
Builds the `clangTidyModernizeModule`. The source list is broad and migration-oriented: auto/nullptr/override/ranges/print/format/string-view/scoped-lock/structured-binding and many more. Risk is substantial source-list churn and overlap with readability/cppcoreguidelines.
