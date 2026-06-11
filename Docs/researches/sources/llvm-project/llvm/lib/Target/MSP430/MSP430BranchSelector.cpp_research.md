# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430BranchSelector.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430BranchSelector.cpp`
Late machine pass that expands out-of-range short branches into longer sequences and may split blocks when a `JCC` is not last. It depends on `getInstSizeInBytes`, block renumbering, and `reverseBranchCondition`; study notes: the algorithm is iterative and offset-sensitive, and its assumptions about layout successors and 10-bit word-relative ranges are central to correctness.
