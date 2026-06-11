# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/ldi.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/ldi.s`
Purpose: checks `xvldi` and `xvrepli.*` immediate-vector creation encodings, plus canonical objdump printing. Important detail: objdump normalizes these to `vldi` forms with encoded immediates rather than preserving the source mnemonic family. Role: protects assembler/disassembler agreement on canonicalization. Study note: this file is useful for understanding alias collapsing in the vector immediate space.
