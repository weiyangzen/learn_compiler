# Research: sources/llvm-project/llvm/test/MC/X86/SNP-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SNP-64.s`
- Purpose: x86-64 encoding test for AMD SNP-related instructions `rmpupdate`, `psmash`, `pvalidate`, `rmpadjust`, `rmpquery`.
- Important coverage: each instruction appears both with explicit architecturally named registers and as a bare mnemonic, always expecting the same fixed encoding.
- Integration role and risks: useful for validating optional-operand syntax normalization in the assembler. The main risk is that operand spellings could be accepted but ignored; this file intentionally asserts that behavior rather than semantic operand checking.
