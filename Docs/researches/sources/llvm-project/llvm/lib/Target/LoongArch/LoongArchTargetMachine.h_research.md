# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.h`
Purpose: declaration of `LoongArchTargetMachine`, including subtarget lookup, object-file lowering, machine-function info creation, and pass config hooks.
Important symbols/configuration: owns `TLOF` and a mutable `SubtargetMap`; declares `isNoopAddrSpaceCast` as always true.
Dependencies: `LoongArchSubtarget`, `CodeGenTargetMachineImpl`, LLVM pass infrastructure.
Integration role: public entry point for the backend used by LLVM target registration and later codegen clients.
Risks: the always-noop addrspace cast claim is a strong semantic contract.
Study notes: most behavior is in the `.cpp`; this header mainly defines ownership boundaries.
