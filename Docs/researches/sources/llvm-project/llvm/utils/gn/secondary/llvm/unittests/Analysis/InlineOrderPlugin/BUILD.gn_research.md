# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/InlineOrderPlugin/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/InlineOrderPlugin/BUILD.gn`
Same pattern as `InlineAdvisorPlugin`, but for `InlineOrderPlugin`. Role is test-only pass/plugin loading without linking full LLVM libs. Risk/study: identical OS/PIC/output-dir assumptions mean failures here are usually infrastructure, not plugin logic.
