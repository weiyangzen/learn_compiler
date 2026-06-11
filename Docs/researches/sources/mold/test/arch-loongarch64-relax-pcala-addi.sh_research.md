# Research: sources/mold/test/arch-loongarch64-relax-pcala-addi.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-loongarch64-relax-pcala-addi.sh`
Tests `la.pcrel` relaxation per-target distance. Near symbols should become `pcaddi`, while farther symbols keep `pcalau12i`; runtime verifies all returned function pointers still work. This covers selective shrinking within one binary.
