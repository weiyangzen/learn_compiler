# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/XeVMOps.td

## Purpose
Defines the XeVM dialect's TableGen declarations for Intel GPU-oriented LLVM dialect extensions, including block memory operations, cache-control attributes, memory fences, prefetches, matrix multiply-add operations, truncation helpers, target attributes, and special-register operations.

## Important APIs/data structures
- `XeVM_Dialect` declares dialect name `xevm`, namespace `::mlir::xevm`, dependency on `LLVM::LLVMDialect`, and cache-control decoration attribute naming.
- `XeVM_Attr` and `XeVM_Op` are common bases; `XeVM_Op` adds custom property printing/parsing through an `<...>` property attribute form.
- Cache-control enums and attributes model load and store cache policies across L1/L2/L3.
- Memory scope/address-space enums feed `xevm.memfence`.
- `XeVM_BlockLoadOp`, `XeVM_BlockStoreOp`, `XeVM_BlockLoad2dOp`, `XeVM_BlockStore2dOp`, `XeVM_PrefetchOp`, and `XeVM_BlockPrefetch2dOp` model subgroup and 2D memory access.
- `XeVM_MMAShapeAttr`, `XeVM_MMATypesAttr`, `XeVM_MMAOp`, and `XeVM_MMAMxOp` model cooperative matrix multiply-add.
- `XeVM_TruncfOp` converts f16/bf16 values to f8/bf8/f4-like destination formats.
- `XeVM_TargetAttr` stores target compilation parameters such as optimization level, triple, chip, flags, and link files.

## Control flow
Most behavior is generated declaratively from op constraints and assembly formats. Several ops request generated verifiers with `hasVerifier = 1`; runtime verification checks are implemented outside this file but are part of the generated op API contract. The `XeVM_Op` base customizes property parse/print control flow by parsing optional `<attribute>` property blocks before normal assembly parsing continues.

## Dependencies
Includes GPU compilation attribute interfaces, LLVM op base definitions, side-effect interfaces, and TableGen enum support. Generated C++ integrates with `XeVMDialect.h` and LLVM module translation.

## Integration points
The dialect models Intel GPU target-specific operations that remain close to LLVM lowering. Memory side-effect annotations (`MemRead`, `MemWrite`) connect with MLIR analyses. The target attribute integrates with GPU compilation/offloading machinery.

## Risks
Cache-control enum spellings, property syntax, and verifier invariants must remain synchronized with translation code. 2D block operations have many integer attributes for tile shape, element size, transposition, and packing; invalid combinations can produce wrong memory behavior if verifiers are incomplete. Matrix operations rely on shape/type attributes matching vector operand/result layouts.

## Test/build signals
Build signals include generation of `XeVMOpsEnums`, attribute, op, and dialect include fragments. Tests should cover assembly syntax, property printing/parsing, verifier failures for invalid 2D and MMA shapes, memory effect modeling, and target attribute defaults.
