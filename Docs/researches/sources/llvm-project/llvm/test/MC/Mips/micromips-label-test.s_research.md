# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-label-test.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-label-test.s`
- Purpose: checks `STO_MIPS_MICROMIPS` symbol tagging as `.set micromips` / `.set nomicromips` toggles within one `.text` section.
- Important symbols/config: labels `f`..`j` span code and data directives (`.word`, `.long`, `.hword`, `.2byte`, `.4byte`, `.8byte`) to show that only labels attached to microMIPS instructions get the flag.
- Integration/risk/study notes: important for linker-visible symbol semantics; demonstrates that merely being in `.text` is not enough and raw data directives do not inherit the microMIPS symbol mark.
