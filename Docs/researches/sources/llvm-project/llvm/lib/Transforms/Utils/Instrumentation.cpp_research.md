# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Instrumentation.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Instrumentation.cpp`
Purpose: shared helper infrastructure for instrumentation passes, especially module-level “already instrumented” checks and safe entry-block preparation.

Important symbols/configuration:
- Hidden flag `ClIgnoreRedundantInstrumentation`.
- `checkIfAlreadyInstrumented(Module&, StringRef)`: module-flag gate plus warning diagnostic.
- `PrepareToSplitEntryBlock(BasicBlock&, iterator)`: hoists entry-only instructions before a split point.
- `createPrivateGlobalForString`: creates private constant string globals with explicit alignment/optional `unnamed_addr`.
- `getOrCreateFunctionComdat`: attaches/creates per-function COMDAT with format-aware selection kind.
- `setGlobalVariableLargeSection`: marks globals for large code model only on x86-64 ELF medium/large models.

Dependencies:
- IR diagnostics, intrinsics, module/global/comdat APIs, and `Triple` target-format inspection.

Integration role:
- Reused by multiple instrumentation transforms to avoid duplicating target/object-format and entry-block correctness logic.
- `PrepareToSplitEntryBlock` is particularly important before inserting control flow into function entry, where static allocas and `llvm.localescape` must remain.

Risks:
- Entry-block splitting is correctness-sensitive; moving too much or too little can break ABI/runtime expectations.
- Redundant instrumentation policy depends on a module flag string contract across passes.
- COMDAT/large-section helpers are target/object-format specific; extending them incorrectly could alter linkage or codegen behavior.

Study notes:
- This file is small but ABI/toolchain relevant: COMDAT selection and code-model adjustments directly affect object emission.
- `moveBeforeInsertPoint` is a tiny helper but central to preserving required entry-block ordering.
