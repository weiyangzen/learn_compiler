# Research: sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkSizeDiff.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkSizeDiff.cpp`
- Implements `size-diff`, comparing two remark files for `asm-printer/InstructionCount` and `prologepilog/StackSize` remarks, then reporting per-function and summary deltas in human or JSON form.
- Important symbols: `InstCountAndStackSize`, `FunctionDiff`, `DiffsCategorizedByFilesPresent`, `processRemark`, `computeDiff`, `outputJSONForAllDiffs`. It depends on meta-aware parsing (`createRemarkParserFromMeta`), JSON output, and `StringMap` accumulation keyed by function name. Risks/study notes: presence classification is inferred from `InstCount == 0`, so functions with only stack-size data or a legitimate zero count are misclassified; `printFunctionDiff` asserts `InstDiff` nonzero, so stack-only changes are omitted from detailed human output even though summaries include stack totals.
