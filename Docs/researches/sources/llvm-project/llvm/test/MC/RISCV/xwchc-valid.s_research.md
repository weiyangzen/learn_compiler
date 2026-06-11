# Research: sources/llvm-project/llvm/test/MC/RISCV/xwchc-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xwchc-valid.s`
Positive explicit-encoding test for all `qk.c.*` `xwchc` instructions. It enumerates a dense set of legal immediates for base-relative and `sp`-relative byte/halfword loads/stores, effectively documenting the bit-placement of compressed offsets. Integration role is opcode/encoding-table coverage for the explicit mnemonics. Risk: very encoding-centric; alias behavior is handled elsewhere. Study note: together with the invalid file, this is a precise spec of allowed immediates for each compressed form.
