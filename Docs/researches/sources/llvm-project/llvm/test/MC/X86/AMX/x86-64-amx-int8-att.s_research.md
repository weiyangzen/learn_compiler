# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-att.s`
Purpose: extensive AT&T-syntax encoding coverage for AMX int8 dot-product instructions. Important instructions are `tdpbssd`, `tdpbsud`, `tdpbusd`, and `tdpbuud`, repeated across multiple operand triplets; the role is byte-level stability for the opcode map. Risk: repetitive but intentionally wide golden coverage. Study note: this suite is about register-form encoding only; memory AMX coverage lives in the tile files.
