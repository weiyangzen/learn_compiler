# Research: sources/llvm-project/llvm/test/MC/Mips/mips-expansions-bad.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-expansions-bad.s`
- Purpose: negative test for pseudo-instruction expansion constraints in 32-bit and 64-bit MIPS modes.
- Important symbols/config: rejects `dli` on 32-bit, oversized immediates in `bne/beq` shortcuts, and unaligned-load pseudos `ulh/ulhu/ulw` on `mips32r6`/`mips64r6` while allowing them again under `.set mips32`.
- Integration/risk/study notes: combines architecture-width gating and ISA-version gating for pseudos, so it is about expansion eligibility rather than raw opcode legality.
