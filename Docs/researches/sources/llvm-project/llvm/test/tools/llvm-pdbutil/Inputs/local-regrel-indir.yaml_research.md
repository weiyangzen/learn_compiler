# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/local-regrel-indir.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/local-regrel-indir.yaml`
DBI stream fixture containing `S_LOCAL` followed by `S_DEFRANGE_REGISTER_REL_INDIR`. Important fields are register `335`, `BasePointerOffset: 48`, `OffsetInUdt: 0`, and the live range tuple. It targets symbol-dumping support for indirect register-relative locals; risk is that numeric register encoding must match the consumer’s architecture table.
