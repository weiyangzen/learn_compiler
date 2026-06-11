# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.h

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.h`
- Purpose: declares the PPC target-machine wrapper around LLVM’s `CodeGenTargetMachineImpl`.
- Important symbols/config: stores object-file lowering, ABI enum, endianness, glibc HWCAP tracking, and the per-function `SubtargetMap`; exposes scheduler factories, TTI, machine-function info creation, ABI/endian queries, and `isNoopAddrSpaceCast`.
- Dependencies/integration: owned by LLVM target registration and queried throughout codegen; delegates most policy to `PPCSubtarget` instances.
- Risks/study notes: intentionally deletes the parameterless `getSubtargetImpl()` to force per-function subtarget handling; this prevents subtle attribute-mismatch bugs but means callers must always supply a `Function`.
