# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBankInfo.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBankInfo.cpp`
Contains the substantive MIPS GlobalISel register-bank selection logic: static bank/value mappings, contextual typing of ambiguous generic ops (`G_LOAD`, `G_STORE`, `G_PHI`, `G_SELECT`, merge/unmerge, implicit-def), and custom application logic that narrows `s64` to `s32` pairs and combines away legalization artifacts. Key symbols are `TypeInfoForMF`, `AmbiguousRegDefUseContainer`, `getInstrMapping`, `applyMappingImpl`, and `CustomMappingID`; integration is central to MIPS GlobalISel correctness, and risks are high because the algorithm recursively infers bank type from neighboring uses/defs, keeps a static per-function cache keyed by function name, and manually cleans state when instructions are destroyed.
