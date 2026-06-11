# Research: sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink-statistics.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink-statistics.cpp`
Purpose: optional statistics plugin for `llvm-jitlink`. Important symbols are CLI opts `pre-prune-total-block-size` / `post-fixup-total-block-size`, `StatsPlugin`, and `enableStatistics`; dependencies are ORC `ObjectLinkingLayer::Plugin` and `LinkGraph`. Integration role: installs graph-pass hooks to accumulate coarse size totals and publishes them at destruction; study note is that `EdgeCountDetails` exists but is unused in this visible subset.
