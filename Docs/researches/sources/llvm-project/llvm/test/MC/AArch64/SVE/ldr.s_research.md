# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr.s`
Purpose: positive encoding/disassembly checks for SVE `ldr` into Z and P registers, covering base-only and extreme VL-scaled offsets. Integration role is regression protection for both assembler acceptance and disassembler pretty-printing under `+sve/+sme` versus `-sve`. Study note: Z and P loads share the same broad addressing form but use different opcode fields.
