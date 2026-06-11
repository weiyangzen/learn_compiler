# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb.s`
Purpose: positive coverage for `ldnt1sb` shorthand and braced syntaxes, with optional scalar offset and `.s/.d` widened results. Integration role is encoding/disassembly protection for sign-extending byte loads plus SVE2-only gating. Study note: compare bytes here with `ldnt1b.s` to see where sign-extension changes the opcode field.
