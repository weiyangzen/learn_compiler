# Research: sources/llvm-project/llvm/unittests/Target/AArch64/InstSizes.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/InstSizes.cpp`
- Purpose: verifies `AArch64InstrInfo::getInstSizeInBytes` for real and pseudo instructions, including MIR-only pseudos and feature-specific sequences.
- Important symbols/config: helpers `createTargetMachine`, `createInstrInfo`, and `runChecks` build a MIR snippet around a synthetic function/jump table; tests cover authenticated instructions, stackmaps/patchpoints/statepoints, `SPACE`, TLS desc call sequences, speculation barriers, jump-table pseudos, `MOVaddr*`, immediate materialization, and MOPS pseudos.
- Dependencies/integration: depends on MIR parser, `MachineModuleInfo`, AArch64 subtarget feature string `+pauth,+mops,+mte`, and instruction-info size calculation logic.
- Risks/study notes: many assertions encode expansion size rather than encoding width of a single opcode; useful when tracing code layout, patchable sequences, and pseudo lowering assumptions.
