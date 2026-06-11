# Research: sources/llvm-project/llvm/lib/Transforms/CFGuard/CFGuard.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/CFGuard/CFGuard.cpp`
- Purpose: function pass that instruments indirect calls on Windows with Microsoft Control Flow Guard. It supports two lowering modes: explicit pre-call validation via `__guard_check_icall_fptr`, or dispatch through `__guard_dispatch_icall_fptr`.
- Important symbols: `CFGuardImpl`, `insertCFGuardCheck`, `insertCFGuardDispatch`, `doInitialization`, `runOnFunction`; constants `GuardCheckFunctionName` and `GuardDispatchFunctionName`; helpers `llvm::isCFGuardCall` and `llvm::isCFGuardFunction`.
- Configuration: enabled only when `Module::getControlFlowGuardMode()` returns `Enabled`. `cfguard-mechanism` module flag can force check or dispatch; otherwise x86_64 defaults to dispatch and other architectures default to check.
- Dependencies: LLVM IR building/manipulation APIs, `CallingConv::CFGuard_Check`, module flags, target triple inspection, operand bundles. Dispatch mode depends on cloning `CallBase` with bundles preserved; check mode preserves `funclet` bundles manually.
- Integration role: part of the transform pipeline for Windows codegen hardening. It rewrites only indirect `CallBase`s without `guard_nocf`. Dispatch mode replaces the original call/invoke entirely; check mode inserts an extra validating call before the original indirect call.
- Risks: `insertCFGuardDispatch` asserts only `CallInst` or `InvokeInst`, while `runOnFunction` collects all `CallBase`s including `CallBr`; dispatch mode would therefore assert on indirect `callbr`. Check mode explicitly handles `callbr` by inserting a normal `CallInst`. Also note `CFGuardCounter` increments during collection rather than after successful rewrite.
- Study notes: `isCFGuardCall` detects either calling-convention based check calls or the `cfguardtarget` operand bundle used by dispatch mode. `getOrInsertGlobal` sets the guard function-pointer globals as `ExternalLinkage` and `DSOLocal`, matching loader-populated Windows guard slots.
