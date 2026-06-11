# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-expansions.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-expansions.s`
Extensive macro-expansion and relocation test for `mips64r2`, split across `-mattr=-xgot` and `+xgot`. It validates long-immediate materialization, `beq/bne` with immediate operands, pseudo-expansion of unaligned loads (`ulhu`, `ulw`), oversized address offsets for many load/store families, and PIC symbol accesses under GOT versus XGOT, including fixup kinds like `%got_disp`, `%got_hi`, and `%got_lo`. This file is especially ABI/tooling-relevant because it locks down exact expansion sequences and temporary-register use (`$1`/`$at`), so backend refactors here are high-churn by design.
