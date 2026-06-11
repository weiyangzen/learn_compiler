# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.h

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.h`
- Declares `XtensaTargetMachine` as the backend’s `CodeGenTargetMachineImpl`, owning object-file lowering state and a mutable map of cached `XtensaSubtarget` instances.
- Important API surface is `getSubtargetImpl`, `createPassConfig`, `getObjFileLowering`, and `createMachineFunctionInfo`; integration role is top-level target-machine plumbing between frontend attributes, backend passes, and per-function subtargets.
