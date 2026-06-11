# Research: sources/llvm-project/llvm/test/MC/Mips/mips-diagnostic-fixup.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-diagnostic-fixup.s`
- Purpose: negative regression for out-of-range standard MIPS PC16 fixups.
- Important symbols/config: two `b foo` instructions, then `.space 131072 - 8, 1` plus one extra `nop` to push the target beyond the branchable range; expects two non-fatal `out of range PC16 fixup` diagnostics.
- Integration/risk/study notes: paired with the passing microMIPS PC16 boundary test; verifies the assembler reports both errors instead of aborting after the first.
