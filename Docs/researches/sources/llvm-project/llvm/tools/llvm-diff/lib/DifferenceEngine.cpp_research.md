# Research: sources/llvm-project/llvm/tools/llvm-diff/lib/DifferenceEngine.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-diff/lib/DifferenceEngine.cpp`
Contains the substantive structural-diff algorithm for LLVM IR. Important components are a custom `PriorityQueue`, `FunctionDifferenceEngine` with operand/block/value unification state, deferred equivalence assumptions for loop/PHI handling via `BlockDiffCandidate`, structural comparison routines for instructions/terminators/constants, edit-distance-style `runBlockDiff`, and top-level module/function diffing including anonymous-function handling and global-value equivalence fallback. Dependencies span many IR node kinds, CFG utilities, ADTs, and the consumer/log APIs; integration role is the core semantic comparator behind `llvm-diff`. Risks/study notes: the algorithm deliberately uses optimistic assumptions to avoid false negatives, but complexity is high; there are many ABI/IR corner cases called out with `FIXME`; and at least one basic-block comparison path (`isa<BasicBlock>(L)` returning `Blocks[...] != R`) is suspicious enough to merit careful review during maintenance.
