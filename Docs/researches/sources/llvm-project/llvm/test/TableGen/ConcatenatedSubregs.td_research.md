# Research: sources/llvm-project/llvm/test/TableGen/ConcatenatedSubregs.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/ConcatenatedSubregs.td`
Purpose: register-info regression for inferred subregister relations across concatenated tuples and mixed explicit/composed subreg indices. Important pieces are `sub0..2`, `ssub0..4`, `DRegs`, `Dtup2`, `Stup2`, and `Stup5`. Role: checks inferred index offsets/sizes plus generated subregs on higher-order tuple registers like `S9_S10_S11_S12_S13`. Risk/study note: this is a good reference for how TableGen infers composite subregs from tuple layouts.
