# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/invalid-instruction.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/invalid-instruction.s`
Purpose: verifies unknown ARM encodings print as `<unknown>` without corrupting surrounding decoding. Key content is a valid branch `b l0` followed by `.inst 0xffffffff`. Integration role is error-path behavior in the ARM disassembler; risk is fallback decoding changes or address/comment formatting drift.
