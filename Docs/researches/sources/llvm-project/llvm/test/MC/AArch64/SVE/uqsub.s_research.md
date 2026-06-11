# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub.s`
Positive test for `uqsub` register-register and immediate forms across `.b/.h/.s/.d`. The RUN matrix checks canonical printing of shifted immediates (`#255, lsl #8` -> `#65280`), feature gating, and a safe MOVPRFX pair; study the immediate encoding model and aliasing of shifted constants.
