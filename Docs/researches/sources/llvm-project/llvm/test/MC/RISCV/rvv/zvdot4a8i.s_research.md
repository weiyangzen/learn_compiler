# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i.s`
Purpose: Positive coverage for packed 8-bit 4-element dot-product vector instructions.
Important symbols/configuration: Requires `+experimental-zvdot4a8i`; covers signed/unsigned/mixed `vdot4a*` in `.vv` and `.vx` forms, masked and unmasked. Scalar operand examples use `s4`.
Dependencies/integration: Tests `Zvdot4a8i` gating, encoding, and disassembly on `riscv64`.
Risks/study notes: This file is broad within one mnemonic family; compare opcode byte changes to understand signedness encoding. Masked/unmasked pairs provide clean vm-bit examples.
