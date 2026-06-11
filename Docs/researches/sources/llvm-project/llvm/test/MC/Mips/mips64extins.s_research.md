# Research: sources/llvm-project/llvm/test/MC/Mips/mips64extins.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64extins.s`
Purpose: validates `dext/dextu/dextm` and `dins/dinsu/dinsm` encoding/disassembly behavior, including alias normalization.
Important symbols/configuration: object path uses `llvm-objdump -d`; asm path checks printer canonicalization. Edge values test when generic `dext/dins` should print as specialized `*m/*u` forms.
Dependencies/integration: exercises instruction aliases in both directions: parse aliases, encode canonical opcode, disassemble back to normalized spelling.
Risks: dual-tool dependence means failures may come from assembler or disassembler.
Study notes: good reference for the boundary between base and specialized extract/insert mnemonics: position/size determine canonical printed form.
