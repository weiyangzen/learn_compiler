# Research: sources/llvm-project/llvm/unittests/Target/AArch64/MatrixRegisterAliasing.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/MatrixRegisterAliasing.cpp`
- Purpose: checks register-overlap relationships for SME ZA matrix/tile register views.
- Important symbols/config: builds an `AArch64InstrInfo` under `+sme`, then queries `AArch64RegisterInfo::regsOverlap` across `ZA`, byte/halfword/word/dword tile aliases (`ZAB*`, `ZAH*`, `ZAS*`, `ZAD*`, `ZAQ*`).
- Dependencies/integration: exercises register-info alias tables generated for SME matrix register classes.
- Risks/study notes: tests parity/stride alias patterns explicitly; useful when debugging allocator, liveness, or asm constraints involving ZA subviews.
