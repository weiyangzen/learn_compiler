# Research: sources/llvm-project/llvm/unittests/Target/DirectX/RegisterCostTests.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/DirectX/RegisterCostTests.cpp`
- Purpose: basic sanity checks for DirectX register-class selection and trivial copy cost.
- Important symbols/config: fixture manually constructs a `DirectXTargetMachine`, retrieves `DirectXSubtarget`, allocates `DirectXTargetLowering`, and creates `DirectXInstrInfo`; tests query `getRepRegClassFor(MVT::i32)` and `getCopyCost()`.
- Dependencies/integration: uses DirectX target registration helpers, target lowering, instr info, and register info.
- Risks/study notes: lightweight coverage only; primarily guards against broken target setup or unexpected nontrivial copy-cost metadata.
