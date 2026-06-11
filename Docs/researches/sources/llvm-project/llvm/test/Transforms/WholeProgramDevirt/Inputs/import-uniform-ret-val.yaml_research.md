# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-uniform-ret-val.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-uniform-ret-val.yaml`
Purpose: import fixture for `UniformRetVal` indirect WPD results. Important schema: each type ID maps one offset to `Kind: Indir` with `ResByArg.1.Kind: UniformRetVal`, `Info: 42`. Integration: parser/transform coverage for value-propagating devirt results. Risks/study notes: same shape is reused across several fixtures with different `Kind`s.
