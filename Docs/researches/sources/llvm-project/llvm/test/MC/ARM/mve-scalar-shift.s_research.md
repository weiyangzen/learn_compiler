# Research: sources/llvm-project/llvm/test/MC/ARM/mve-scalar-shift.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-scalar-shift.s`
Purpose: covers scalar MVE shift/saturate instructions like `asrl/lsll/lsrl`, `sqrshr*`, `sqshl*`, `uqrsh*`, `urshr*`, alongside conditional-select aliases such as `cinc/cinv/cneg/cset/csetm/csel`. Dependencies/integration: the file proves that only the MVE scalar-shift subset is feature-gated, while the conditional-select aliases remain available without MVE, and it validates odd/even register-class restrictions, shift ranges, and saturation immediates; `nopeq` is included to keep IT-state-sensitive checks stable when non-MVE parsing fails early.
