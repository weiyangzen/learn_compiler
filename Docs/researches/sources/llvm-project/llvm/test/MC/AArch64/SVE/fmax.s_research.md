# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax.s`
- Positive test for both `fmax` immediate and register forms.
- Important details: immediate spellings are canonicalized in disassembly (`#0.000...` prints as `#0.0`), register forms require tied destination/first source, and `movprfx` compatibility is valid for both immediate and register variants.
- Integration role is both parser and encoder coverage for the special two-immediate domain `{0.0, 1.0}`.
