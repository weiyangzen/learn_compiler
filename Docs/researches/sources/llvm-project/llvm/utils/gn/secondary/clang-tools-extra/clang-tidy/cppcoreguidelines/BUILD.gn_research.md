# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/cppcoreguidelines/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/cppcoreguidelines/BUILD.gn`
Builds the `clangTidyCppCoreGuidelinesModule`. The sources map closely to guideline families around ownership, casts, bounds, initialization, virtuals, and API design; deps pull in `misc`, `modernize`, and `readability`. Risk is extensive overlap with adjacent modules and high churn as guideline interpretations evolve.
