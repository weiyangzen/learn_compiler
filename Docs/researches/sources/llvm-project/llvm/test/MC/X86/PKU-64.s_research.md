# Research: sources/llvm-project/llvm/test/MC/X86/PKU-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PKU-64.s`
- Purpose: 64-bit counterpart of the PKU encoding test.
- Important symbols/configuration: same instruction bytes as 32-bit, but under `-triple x86_64-unknown-unknown`.
- Integration role and risks: confirms mode-independent opcode emission for these no-operand instructions. Narrow scope means regressions in feature predicates or objdump rendering would need separate tests.
