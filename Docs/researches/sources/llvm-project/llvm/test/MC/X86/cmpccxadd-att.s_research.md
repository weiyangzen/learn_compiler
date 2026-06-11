# Research: sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att.s`
Purpose: exhaustive AT&T encoding test for the `cmpccxadd` family, plus a 32-bit rejection path. Important symbols/config: many condition variants, both 32-bit and 64-bit GPR forms, diverse memory addressing, and `ERROR-COUNT-193` ensuring i386 rejects all instances. Integration role: strong coverage of operand-size selection, VEX/REX handling, and 64-bit-only feature gating; risk/study note: huge matrix is good for encoder regressions, but difficult to maintain if mnemonic inventory changes.
