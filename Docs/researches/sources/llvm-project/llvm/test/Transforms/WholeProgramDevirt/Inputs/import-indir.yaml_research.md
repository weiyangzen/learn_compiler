# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-indir.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-indir.yaml`
Purpose: rich import fixture for indirect WPD decisions and per-argument result maps. Important schema: `GlobalValueMap` entries with `ImportType`, `NoRenameOnPromotion`, various virtual-call lists, plus `TypeIdMap.typeid1.WPDRes` offsets `0` and `4`, where offset `4` has `ResByArg` cases mapping argument tuples to `UniformRetVal` infos. Integration: stresses importer parsing for indirect-call devirt plus promotion policy flags. Risks/study notes: best single schema example for WPD import structure in this subset.
