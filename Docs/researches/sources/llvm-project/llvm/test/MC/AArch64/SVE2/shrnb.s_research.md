# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb.s`
Purpose: positive encode/decode coverage for `shrnb` across legal width pairs and boundary immediates. Integration role is opcode regression protection for non-rounding shift-right narrow bottom. Study note: `--no-print-imm-hex` is again used to stabilize immediate formatting in checks.
