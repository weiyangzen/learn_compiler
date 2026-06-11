# Research: sources/llvm-project/llvm/test/TableGen/bare-minimum-psets.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/bare-minimum-psets.td`
Register-info generation test for the smallest valid pressure-set configuration. `D_32` alone gets a pressure set while `S_32`, `SD_32`, and tuple-derived classes suppress theirs via `GeneratePressureSet = 0`; dependency is `llvm/Target/Target.td`. Risk covered is accidental generation of empty/extra pressure sets and incorrect RC-to-pset mapping.
