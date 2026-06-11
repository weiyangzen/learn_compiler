# Research: sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.cpp

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.cpp`
- `Purpose:` out-of-line implementation for X86 per-`MachineFunction` state, mainly YAML MIR support, cloning, and one stack-layout helper.
- `Important symbols/config:` `yaml::X86MachineFunctionInfo` ctor and `mappingImpl`, `X86MachineFunctionInfo::clone`, `initializeBaseYamlFields`, `setRestoreBasePointer`.
- `Dependencies:` `X86MachineFunctionInfo.h`, `X86RegisterInfo`, `MachineRegisterInfo`, `TargetSubtargetInfo`.
- `Integration role:` enables MIR serialization/deserialization of X86-specific fields and preserves them when cloning machine functions.
- `Behavioral highlights:` `setRestoreBasePointer(const MachineFunction*)` lazily computes a negative frame offset by scanning callee-saved regs and subtracting slot size for GPR32/GPR64 saves.
- `Risks:` `RestoreBasePointerOffset` is a `signed char`; large callee-saved areas could overflow if assumptions change. The helper also depends on callee-saved ordering and register-class membership.
- `Study notes:` pair this with the header to understand which fields actually round-trip through MIR; only `AMXProgModel` is visibly serialized here.
