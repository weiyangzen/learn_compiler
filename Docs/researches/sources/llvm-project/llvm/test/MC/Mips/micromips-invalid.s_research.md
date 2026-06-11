# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-invalid.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-invalid.s`
- Purpose: negative test for many invalid microMIPS operands, immediates, register classes, and compressed forms.
- Important symbols/config: `not llvm-mc ... -mattr=micromips`; exercises diagnostics for `addiur1sp`, `addiusp`, `andi16`, `lwm16/swm16`, `lwm32/swm32`, `addiupc`, compressed loads/stores, `cache/pref`, `movep`, `break`, `wait`, `prefx`, `jraddiusp`, and invalid register numbers.
- Integration/risk/study notes: this is a diagnostic contract, not just rejection coverage; wording and operand-location precision matter because `FileCheck` matches exact error classes.
