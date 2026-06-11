# Research: sources/llvm-project/llvm/test/MC/Mips/micromips64-unsupported.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips64-unsupported.s`
- Purpose: verifies that microMIPS is rejected entirely for MIPS64 and MIPS64R6 targets/ABIs.
- Important symbols/config: negative runs for `mips64`/`mips64r6` with `n32` and `n64`, checking top-level fatal messages `microMIPS64 is not supported` and `microMIPS64R6 is not supported`.
- Integration/risk/study notes: this is feature-policy coverage, not encoding coverage.
