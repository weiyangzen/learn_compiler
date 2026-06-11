# Research: sources/mold/test/arch-loongarch64-relax-got-load.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-loongarch64-relax-got-load.sh`
Validates GOT-load relaxation on LoongArch64. A GOT-based access to `foo` in PIE may relax to `pcaddi` when close/aligned, but must stay as multi-instruction sequence when sections are forced far apart. It covers distance-sensitive transformation.
