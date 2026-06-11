# Research: sources/llvm-project/llvm/lib/Target/X86/X86CallFrameOptimization.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CallFrameOptimization.cpp`
- Pre-regalloc size optimization that turns stack-argument stores in call setup sequences into pushes, shrinking encodings and sometimes reducing register pressure by allowing memory-to-push folding.
- Important pieces are `CallContext`, `isLegal`, `isProfitable`, `collectCallInfo`, `adjustCallSequence`, and `canFoldIntoRegPush`; legality rejects Darwin unwind-encoding hazards, Win64 SP restrictions, unclosed/nested frame setups, and stack-probe-sized call frames, while profitability uses a byte-oriented heuristic around reserved call frames and alignment.
- Study notes and risks: pattern matcher is intentionally strict about contiguous slot writes and SP-relative stores; it updates CFI per push when frame-pointer-less; folding is very conservative, so many valid cases are left on the table by design.
