# Research: sources/llvm-project/llvm/unittests/Target/LoongArch/InstSizes.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/LoongArch/InstSizes.cpp`
Purpose: validates `LoongArchInstrInfo::getInstSizeInBytes` across inline asm, pseudo atomics, and statepoint lowering-visible instructions. Important symbols are `createTargetMachine`, `createInstrInfo`, and `runChecks`, which synthesizes a MIR document with optional IR prelude, parses it, materializes a `MachineFunction`, and runs a callback against it. Dependencies include MIR parser, `MachineModuleInfo`, target registration, `LoongArchSubtarget`, and `LoongArchInstrInfo`. Integration role: protects size accounting used by later codegen/layout consumers, especially pseudo expansion estimates. Risks/study notes: expected byte counts encode backend expansion knowledge directly, so instruction selection or pseudo lowering changes will require synchronized test updates.
