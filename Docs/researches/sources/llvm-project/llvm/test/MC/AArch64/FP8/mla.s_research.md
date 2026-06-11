# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/mla.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/mla.s`
Purpose: positive encoding/disassembly test for FP8 MLA/MLALL vector and indexed forms. Important mnemonics are `fmlalb`, `fmlalt`, `fmlallbb`, `fmlallbt`, `fmlalltb`, and `fmlalltt`; checks cover feature gating, unknown decoding, and varied lane-indexed forms. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+fp8fma`. Risks/study notes: the `bb/bt/tb/tt` suffixes encode source-half selection and are the main thing to track.
