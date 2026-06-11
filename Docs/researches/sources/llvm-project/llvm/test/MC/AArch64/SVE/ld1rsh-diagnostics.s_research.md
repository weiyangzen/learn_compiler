# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh-diagnostics.s`
Purpose: negative coverage for signed replicated halfword loads `ld1rsh`. Important checks enforce multiples-of-2 offsets in `[0,126]`, disallow `.b/.h` destinations, restrict predicates, and forbid MOVPRFX-following use. Integration role: validator for sign-extending 16-bit scalar loads into `.s/.d` vectors. Risks/study notes: offset and destination-width rules together distinguish it from both `ld1rh` and `ld1rsb`.
