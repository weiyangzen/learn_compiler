# Research: sources/mold/test/arch-riscv64-relax-got.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-relax-got.sh`
RISC-V GOT-load relaxation regression across several absolute-symbol magnitudes. Executables with and without relax must behave identically, and the relaxed output should contain immediate loads for suitable cases. It exercises constant-folding of GOT indirections.
