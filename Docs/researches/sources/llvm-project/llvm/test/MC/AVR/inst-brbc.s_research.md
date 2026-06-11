# Research: sources/llvm-project/llvm/test/MC/AVR/inst-brbc.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-brbc.s`
Purpose: covers generic `brbc` encoding plus alias disassembly back to specific condition mnemonics (`brvc`, `brcc`, etc.) and relocation emission `R_AVR_7_PCREL`. Important detail is the `.short` values that test disassembler aliasing independently of assembler parsing. Risk: alias naming and relocation offsets are both under test.
