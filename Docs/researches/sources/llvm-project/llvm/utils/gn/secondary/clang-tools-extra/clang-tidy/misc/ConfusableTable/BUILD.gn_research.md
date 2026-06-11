# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/misc/ConfusableTable/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/misc/ConfusableTable/BUILD.gn`
Builds `clang-tidy-confusable-chars-gen`, the generator feeding `Confusables.inc`. It depends only on LLVM `Support` and compiles `BuildConfusableTable.cpp`. Integration role is data generation for identifier-confusables diagnostics.
