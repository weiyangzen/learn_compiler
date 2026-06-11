# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreLowerThreadLocal.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreLowerThreadLocal.cpp`
Defines a `ModulePass` that lowers XCore thread-local globals into arrays indexed by hardware thread ID. Important configuration is the hidden `-xcore-max-threads` option, plus helpers `createLoweredType`, `createLoweredInitializer`, `rewriteNonInstructionUses`, and `lowerGlobal`, which inserts `llvm.xcore.getid` and an in-bounds GEP to address the per-thread slot. It depends on LLVM IR mutation utilities, `IRBuilder`, XCore intrinsics, and constant-expression rewriting; `XCoreTargetMachine` schedules it in `addPreISel()`. Risks/study notes: unsupported TLS shapes are deliberately skipped so the backend can fail later; constant-expression users are materialized into instructions, including PHI-edge splitting; the model is fixed-size TLS emulation, not real ELF TLS.
