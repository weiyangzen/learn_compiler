# Research: sources/llvm-project/llvm/utils/TableGen/llvm-tblgen.cpp

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/TableGen/llvm-tblgen.cpp`
Same wrapper pattern as `llvm-min-tblgen.cpp`. The comment explains the purpose: keep `llvm::cl` static registration linked into both executables while centralizing the actual implementation in `tblgen_main`.
