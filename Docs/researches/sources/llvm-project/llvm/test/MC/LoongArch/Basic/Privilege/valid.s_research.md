# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/valid.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/valid.s`
Broad privilege-instruction encoding suite. Shared coverage includes CSR ops, IOCSR reads/writes, cache/TLB ops, `lddir`, `ldpte`, `ertn`, `dbcl`, and `idle`; LA64 adds `iocsrrd.d` and `iocsrwr.d`; it integrates as the positive companion to the privilege invalid tests. Risk is moderate due to many subsystems in one file.
