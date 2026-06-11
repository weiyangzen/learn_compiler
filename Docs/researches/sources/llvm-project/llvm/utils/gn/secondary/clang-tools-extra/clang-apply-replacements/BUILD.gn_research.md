# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-apply-replacements/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-apply-replacements/BUILD.gn`
Builds `clangApplyReplacements`, the library behind replacement-application tooling. Deps show it works at rewrite/refactoring/tooling-core level rather than full frontend level. Risk is semantic reliance on replacement ordering/format behavior not visible here.
