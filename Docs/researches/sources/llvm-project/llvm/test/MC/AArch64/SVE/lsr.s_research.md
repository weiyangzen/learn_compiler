# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr.s`
Purpose: positive MC coverage for `lsr` immediate, predicated immediate, predicated register, wide-register shift-count, and MOVPRFX-compatible forms. Integration role is to pin both encoding bytes and disassembler canonical forms at the valid extrema like `#8/#16/#32/#64`. Study note: compare directly with `lsl.s` to see operand-shape parity but different immediate legality and opcode fields.
