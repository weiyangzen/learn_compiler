# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.h

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.h`
- Purpose: declaration of the RISC-V-specific `MachineFunctionInfo` payload and its YAML serialization shape.
- Important symbols: state fields for varargs, RVV stack sizing/alignment, libcalls, push/pop, interrupt CSR spill slots, indirect arg forwarding, sign-extended registers, dynamic allocation, and `CFProtectionBranch`; public queries like `useSaveRestoreLibCalls`, `isPushable`, `useQCIInterrupt`, `useSiFiveInterrupt`, `hasImplicitFPUpdates`.
- Dependencies/config: includes `RISCVSubtarget`, `MachineFunction`, MIR YAML mapping, and exposes enums `PushPopKind` and `InterruptStackKind`.
- Integration role: contract used across frame lowering, interrupt handling, branch protection, musttail forwarding, and MIR serialization/deserialization.
- Risks/study notes: several getters lazily allocate stack objects or depend on function/subtarget state; `useSaveRestoreLibCalls` and push/pop decisions intentionally embed ABI/feature exclusions, so callers should prefer these helpers instead of duplicating logic.
