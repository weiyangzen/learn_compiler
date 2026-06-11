# Research: sources/llvm-project/llvm/unittests/MIR/MachineMetadata.cpp

Source group: `group-007252-a0565779aa0d`
Grouped report: `Docs/researches/groups/group-007252-a0565779aa0d_research.md`

## `sources/llvm-project/llvm/unittests/MIR/MachineMetadata.cpp`
- Purpose: tests machine-level metadata numbering, tracking, and MIR printing, plus a few `MachineFunctionProperties`/meta-instruction invariants.
- Important symbols: fixture `MachineMetadataTest`, `addHooks()` for `ModuleSlotTracker` process hooks, `createTargetMachine()`, `parseMIR()`, `print()` helper, `checkOutput()` using `FileCheck`.
- Dependencies: `MIRParser`, `MIRPrinter`, `MachineModuleSlotTracker`, `ModuleSlotTracker`, `MDBuilder`, `MachineMemOperand` AA metadata (`!alias.scope`, `!noalias`), and multiple targets (`AArch64`, `X86`, `AMDGPU`, `PowerPC`).
- Integration role: validates that machine-only metadata nodes get stable slot assignment and printer emission distinct from IR metadata, and that MIR parsing sets properties like `hasTiedOpsRewritten()` correctly.
- Risks: output expectations are exact-string based and sensitive to printer formatting, register renumbering, and target-specific operand printing; target absence causes skips.
- Study notes: the core trick is `ModuleSlotTracker` hooks that explicitly create slots for metadata only visible from machine operands; the `isMetaInstruction` test enumerates pseudo/debug instructions considered non-semantic for codegen flow.
