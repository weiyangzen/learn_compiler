# Research: sources/llvm-project/llvm/test/MC/AVR/hex-immediates.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/hex-immediates.s`
Purpose: proves AVR disassembly respects the `--print-imm-hex` flag, printing `ldi r24, 0x42` versus decimal `66`. Integration role is objdump presentation, not MC parsing. Study note: useful for toolchain UX consistency.
