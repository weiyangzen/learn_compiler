# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-invalid.s`
Purpose: negative coverage for prefetch hint syntax and extension gating. Important symbols/config: malformed operands, out-of-range or non-32-byte-multiple offsets, symbol rejection, and explicit rejection of `cbo.*` instructions from sibling zicbo extensions. Dependencies/integration: validates special immediate semantics for prefetch hints; risk/study note: makes clear these hints are not generic load/store immediates.
