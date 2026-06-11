# Research: sources/llvm-project/llvm/unittests/CodeGen/RegAllocScoreTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/RegAllocScoreTest.cpp`
- Purpose: validates `calculateRegAllocScore()` counting and weighting logic.
- Important symbols/config: imports global CLI weights (`CopyWeight`, `LoadWeight`, `StoreWeight`, `CheapRematWeight`, `ExpensiveRematWeight`); builds a static table of mock `MCInstrDesc`s with opcode/flag combinations for copy/load/store/remat/debug/inlineasm/kill.
- Dependencies: private header `../lib/CodeGen/RegAllocScore.h`, `MFCommon.inc`, synthetic `MachineBasicBlock` frequency lambda, and a caller-supplied remat classifier.
- Integration role: ensures score accumulation ignores debug/kill/inline-asm noise, counts mixed `MayLoad`/`MayStore` cases correctly, and computes the weighted scalar score from per-class counts.
- Risks: test couples directly to descriptor-flag interpretation and externally defined `cl::opt` defaults; CLI default changes or scoring-category refactors will shift expectations.
- Study notes: useful for understanding that rematerialization classification is external to instruction flags, while load/store/copy classification is descriptor-driven.
