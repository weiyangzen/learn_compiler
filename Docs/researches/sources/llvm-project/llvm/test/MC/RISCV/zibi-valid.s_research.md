# Research: sources/llvm-project/llvm/test/MC/RISCV/zibi-valid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-valid.s`
Purpose: positive encoding/disassembly coverage for `beqi` and `bnei` plus missing-extension failures. Important cases hit signed compare-immediate boundaries, near-limit branch offsets, and an unresolved symbol form (`undef+1`) that disassembles as inverted branch plus jump with `R_RISCV_JAL`; integration role is end-to-end MC/object/relocation coverage for `Zibi`; risk is that printed target addresses vary with layout, so the test relies on canonical objdump behavior.
