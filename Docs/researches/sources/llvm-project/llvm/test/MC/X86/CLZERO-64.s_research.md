# Research: sources/llvm-project/llvm/test/MC/X86/CLZERO-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CLZERO-64.s`
- Purpose: 64-bit smoke test for `clzero`.
- Important symbols/config: Same single encoding assertion as the 32-bit file, under x86_64 triple.
- Dependencies: x86-64 MC parser/encoder path.
- Integration role: Confirms mode-independent emission for an operand-less instruction.
- Risks: Extremely small; only presence/encoding is tested.
- Study notes: Useful for confirming the instruction is not accidentally mode-restricted in the assembler.
