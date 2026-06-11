# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-zfhmin-zvfh-valid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-zfhmin-zvfh-valid.s`
Purpose: narrow compatibility test proving `fli.h` is accepted when half support comes from `Zvfh` alongside `Zfhmin`. Important configuration is `-mattr=+zfa,+zfhmin,+zvfh`; integration role is guarding the feature-combination logic for half-precision Zfa instructions; risk is that this is only a single-instruction probe, so broader Zvfh/Zfa interactions are out of scope.
