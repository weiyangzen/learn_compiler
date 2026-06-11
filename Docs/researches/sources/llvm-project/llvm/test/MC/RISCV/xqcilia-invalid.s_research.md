# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilia-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilia-invalid.s`
Negative operand/range checks for Qualcomm large-immediate arithmetic (`qc.e.addai/addi/andai/andi/orai/ori/xorai/xori`). It enforces nonzero destination/source registers, operand counts, wide full-constant range for accumulator-immediate forms, narrower signed 26-bit range for binary register-immediate forms, and feature gating. Integration role is parser validation for a family that mirrors normal ALU ops with extended immediates. Risk: many similar mnemonics increase copy/paste maintenance risk. Study note: the `...ai` forms implicitly use the destination as source, while `...i` forms take an explicit source register.
