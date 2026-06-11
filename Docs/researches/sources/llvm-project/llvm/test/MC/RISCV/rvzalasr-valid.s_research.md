# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzalasr-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzalasr-valid.s`
Purpose: Positive coverage for load-acquire/store-release instructions.
Important symbols/configuration: Requires `+zalasr`; covers `lb/lh/lw.aq`, `.aqrl`, and `sb/sh/sw.rl`, `.aqrl`, with missing-extension diagnostics when run bare.
Dependencies/integration: Tests custom AQ/RL-qualified load/store mnemonics outside the AMO/LRSC space.
Risks/study notes: The file shows LLVM canonicalizes `0(a0)` to `(a0)` in disassembly. It also encodes the semantic split: loads use acquire variants, stores use release variants.
