# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.cpp`
- Purpose: implementation of per-function RISC-V machine metadata, cloning/YAML plumbing, and policy derivation from function/module attributes.
- Important symbols: ctor reading `cf-protection-branch`, `stack-probe-size`, and `probe-stack`; `getInterruptStackKind`; `getPushPopKind`; `hasImplicitFPUpdates`; `addSExt32Register`/`isSExt32Register`.
- Dependencies/config: depends on `RISCVSubtarget` frame alignment, module flags, function attributes like `interrupt`, `probe-stack`, `stack-probe-size`, and extension checks (`Zcmp`, vendor `Xqccmp`).
- Integration role: central store for backend state that later passes/query code use for stack layout, interrupt lowering, push/pop strategy, CFI behavior, and control-flow protection.
- Risks/study notes: stack probe size is rounded down to transient stack alignment but clamped to at least alignment; push/pop selection is intentionally disabled for varargs and SiFive interrupt cases, and `CFProtectionBranch` is module-flag driven rather than per-function.
