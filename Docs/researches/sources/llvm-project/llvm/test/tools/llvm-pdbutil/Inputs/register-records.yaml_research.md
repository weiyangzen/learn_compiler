# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/register-records.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/register-records.yaml`
Compact DBI fixture for `S_REGREL32` and `S_REGREL32_INDIR`. It exercises printing of ordinary and indirect register-relative symbols with `RSP`, offsets `56` and `64`, and an `OffsetInUdt` for member access. Integration role is narrow but ABI-relevant because these are low-level CodeView symbol record forms.
