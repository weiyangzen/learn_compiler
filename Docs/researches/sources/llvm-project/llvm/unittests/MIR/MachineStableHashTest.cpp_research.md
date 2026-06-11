# Research: sources/llvm-project/llvm/unittests/MIR/MachineStableHashTest.cpp

Source group: `group-007252-a0565779aa0d`
Grouped report: `Docs/researches/groups/group-007252-a0565779aa0d_research.md`

## `sources/llvm-project/llvm/unittests/MIR/MachineStableHashTest.cpp`
- Purpose: verifies `MachineStableHash` treatment of global symbol names embedded in MIR call operands.
- Important symbols: fixture `MachineStableHashTest`, `createTargetMachine()`, `parseMIR()`, and direct comparisons via `stableHashValue(*MF)`.
- Dependencies: `MachineStableHash`, MIR parsing, `MachineModuleInfo`, and AArch64 target creation.
- Integration role: regression coverage for hash normalization rules so machine-function hashing is stable across known auto-generated symbol suffixes.
- Risks: expectations are policy-specific: `.llvm.{number}` and `.__uniq.{number}` are ignored, while `.content.{number}` and arbitrary suffixes are not; changes to normalization policy will intentionally break these tests.
- Study notes: the tests compare structurally identical functions differing only in callee spelling, making this file a compact spec for which suffix families contribute to stable hashes.
