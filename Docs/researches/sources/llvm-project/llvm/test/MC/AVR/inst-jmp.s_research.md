# Research: sources/llvm-project/llvm/test/MC/AVR/inst-jmp.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-jmp.s`
Exercises 4-byte absolute `jmp` under `-mattr=jmpcall`, including positive, negative, zero, symbolic, and boundary bit-pattern cases. Important symbols are the `R_AVR_CALL` relocation for `foo+1` and the canonical disassembly of negative immediates; main risk is fixup packing across split opcode/immediate fields.
