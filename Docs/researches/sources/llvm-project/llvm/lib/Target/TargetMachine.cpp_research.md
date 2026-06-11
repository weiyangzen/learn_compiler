# Research: sources/llvm-project/llvm/lib/Target/TargetMachine.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/TargetMachine.cpp`
- Purpose: implements generic `TargetMachine` behavior around code model, TLS model, symbol naming, DSO-local assumptions, streamer stubs, and target IR analysis.
- Important symbols/config: `NoKernelInfoEndLTO`, `isLargeGlobalValue`, `resetTargetOptions`, `getMaxCodeSize`, `shouldAssumeDSOLocal`, `getTLSModel`, `getTargetTransformInfo`, `getSymbol`, `parseBinutilsVersion`.
- Dependencies/integration: used by all backends; object-file lowering and IR/global metadata queries feed codegen and linking decisions.
- Risks: many decisions are object-format and relocation-model sensitive; `resetTargetOptions` mutates target-global state from function attributes and is explicitly marked as undesirable technical debt.
- Study notes: this file explains the generic contract that SystemZ/VE target machines extend.
