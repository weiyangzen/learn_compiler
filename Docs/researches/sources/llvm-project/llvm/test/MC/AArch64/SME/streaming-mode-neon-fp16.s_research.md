# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-fp16.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-fp16.s`
Feature-interaction test for scalar FP16 instructions while targeting streaming mode. With `-mattr=+sme,+fullfp16`, it expects normal encodings for `fmulx`, `frecps`, `frsqrts`, `frecpe`, `frecpx`, and `frsqrte`; without Neon it expects `instruction requires: fullfp16`. Integration role is proving that streaming mode does not block these scalar FP16 forms when the necessary FP16 feature is enabled.
