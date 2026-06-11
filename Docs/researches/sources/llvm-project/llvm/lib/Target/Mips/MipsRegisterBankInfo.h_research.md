# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBankInfo.h

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBankInfo.h`
Declares the MIPS register-bank selector API and the internal ambiguity-analysis machinery used by the `.cpp` implementation. The most important study items are the `InstType` lattice (`Integer`, `FloatingPoint`, `Ambiguous`, `AmbiguousWithMergeOrUnmerge`) and the helper classes for traversing copy chains and caching inferred types; this header makes clear that custom narrowing/splitting is a designed part of bank selection rather than a later legalization accident.
