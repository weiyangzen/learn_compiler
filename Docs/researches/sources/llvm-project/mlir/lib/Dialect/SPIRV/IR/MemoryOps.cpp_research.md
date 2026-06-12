# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/MemoryOps.cpp

## Purpose

`MemoryOps.cpp` implements parsing, printing, building, and verification for SPIR-V memory operations: access chains, loads, stores, memory copies, pointer access chains, and function-local variables.

## Important APIs/data structures

- Memory attribute helpers: `parseMemoryAccessAttributes()`, `parseSourceMemoryAccessAttributes()`, `printMemoryAccessAttribute()`, `printSourceMemoryAccessAttribute()`, `verifyMemoryAccessAttribute()`, and `verifySourceMemoryAccessAttribute()`.
- Type helpers: `verifyLoadStorePtrAndValTypes()` and `getElementPtrType()`.
- Access-chain operations: `AccessChainOp`, `InBoundsPtrAccessChainOp`, and `PtrAccessChainOp`.
- Load/store/copy operations: `LoadOp`, `StoreOp`, and `CopyMemoryOp`.
- Variable handling: `VariableOp::parse()`, `print()`, and `verify()`.

## Control Flow

Memory access parsing optionally reads bracketed memory access flags and an alignment value when `Aligned` is present. Printers elide storage-class and memory-access attributes that are represented in custom syntax. Verification enforces that `Aligned` and alignment values appear together, with separate target and source checks for `CopyMemoryOp`.

Access-chain building and verification compute the result pointer type by walking the pointee composite type through indices. Struct indices must come from integer SPIR-V constants and be in bounds. Load/store parsing reconstructs pointer types from a printed storage class and element type; verification checks pointee/value type equality. `VariableOp` parsing handles optional initializers and decorations, then verifies function storage class, initializer source, disallowed global-only decorations, and physical storage buffer aliasing decorations.

## Dependencies

The file depends on SPIR-V enums, generated ops, SPIR-V op/parsing utilities, SPIR-V types, MLIR diagnostics, and LLVM string/casting utilities.

## Integration Points

These implementations back the generated memory op classes in `MLIRSPIRVDialect`. They integrate with SPIR-V custom assembly, pointer/composite type modeling, variable decorations, and constant/global-variable operations used as valid initializers.

## Risks

Access-chain verification depends on extracting constant struct indices and can reject otherwise dynamic-looking indices into structs. Memory access attributes have paired alignment invariants for both target and source sides. `VariableOp` is intentionally function-local only; module-level variables belong to `spirv.GlobalVariable`, so storage-class checks must stay strict.

## Test/build signals

Tests should cover load/store custom assembly, aligned and non-aligned memory access combinations, copy-memory source/target attributes, access-chain type inference and bad struct indices, variable initializer restrictions, disallowed descriptor/binding/builtin attributes, and physical-storage-buffer aliasing decorations. Build signal is successful compilation into `MLIRSPIRVDialect`.
