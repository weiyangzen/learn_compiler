# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceTargetFeaturesAttr.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceTargetFeaturesAttr.cpp`
Reduces comma-separated entries inside the `"target-features"` function attribute. It parses the string by commas, keeps selected fragments, then either rewrites or removes the attribute entirely. Dependencies are `StringRef::split`, `ListSeparator`, and function attribute APIs. Risk: the file explicitly notes this is syntactic rather than semantic feature parsing, so implied/overridden feature interactions are ignored.
