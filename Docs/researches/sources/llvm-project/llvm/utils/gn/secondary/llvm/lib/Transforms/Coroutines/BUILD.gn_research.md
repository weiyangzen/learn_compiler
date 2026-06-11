# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/Coroutines/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/Coroutines/BUILD.gn`
Purpose: defines `LLVMCoroutines`. Key symbols: sources for early/split/frame/cleanup/elide/materialization/spill/suspend analysis passes. Dependencies: config, Analysis, IR, Support, IPO, Scalar, Utils. Integration: dedicated coroutine transform pipeline pieces. Risks/study: pass ordering likely matters; file names reflect pipeline stages.
