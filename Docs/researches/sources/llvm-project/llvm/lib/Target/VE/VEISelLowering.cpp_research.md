# Research: sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.cpp

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.cpp`
Purpose: main VE DAG lowering implementation for calling convention, addresses, stack ops, atomics, TLS, vector/mask/f128 loads and stores, SjLj EH, jump tables, DAG combines, inline asm constraints, and optimization hooks.

Important symbols/configuration:
- Calling convention plumbing via `VEGenCallingConv.inc`, `getReturnCC`, `getParamCC`, `LowerReturn`, `LowerFormalArguments`, `LowerCall`, `CanLowerReturn`.
- Register-class setup and legal-action tables in `initRegisterClasses`, `initSPUActions`, `initVPUActions`.
- Address formation: `withTargetFlags`, `makeHiLoPair`, `makeAddress`, PIC GOT/GOTOFF/GOT-load behavior.
- Custom lowerers for atomics, TLS GD model, `f128` split load/store, mask load/store (`LVM*` / `SVM*` chunked through `i64`), varargs, dynamic stack allocation, SjLj, build/extract/insert vector elements.
- Vector lowering integration: `lowerToVVP`, `legalizeInternalVectorOp`, packed split/legalization entrypoints are declared and dispatched here.
- DAG combines: `combineSelect`, `combineSelectCC`, `combineTRUNCATE`.
- Jump table support includes PIC custom encoding and relocation base calculation.

Dependencies/integration:
- Core backend nexus; depends on `VEISelLowering.h`, `VECustomDAG`, `VEInstrBuilder`, `VEMachineFunctionInfo`, `VERegisterInfo`, `VESelectionDAGInfo`, and many LLVM codegen subsystems.
- Feeds custom nodes to instruction selection and emits custom inserter pseudos consumed later in MIR.

Risks/study notes:
- Many ABI details are manually mirrored here: `f32` packed into `i64`, reserved argument area, vararg offsets, TLS call sequence.
- `prepareSymbol` appears to ignore its `Symbol` parameter for PIC external calls and emits `addExternalSymbol("abort")` in the `GETFUNPLT` case; that is worth verifying as a potential bug or placeholder.
- Several vector paths are partial: constant-index packed extract/insert optimizations are TODO, some mask/reduction support is absent, and many operations fall back to expansion/custom legalization.
- `lowerLOAD` and `lowerSTORE` intentionally avoid frame-index expansion to defer dependency-sensitive handling to frame-index elimination.
