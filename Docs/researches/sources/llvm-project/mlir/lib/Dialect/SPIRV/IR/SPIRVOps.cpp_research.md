# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVOps.cpp

## Purpose
This file implements custom builders, parsers, printers, verifiers, naming hooks, and utility functions for many SPIR-V dialect operations. It complements TableGen op declarations with operation-specific semantics not expressible or not convenient in ODS.

## Important APIs/data structures
Shared functions include `extractValueFromConstOp`, `verifyMemorySemantics`, `printVariableDecorations`, `parseOneResultSameOperandTypeOp`, `verifyBlockReadWritePtrAndValTypes`, `getElementType`, extended arithmetic parse/print/verify helpers, and `verifyShiftOp`. Implemented ops include `AddressOfOp`, `CompositeConstructOp`, `CompositeExtractOp`, `CompositeInsertOp`, `ConstantOp`, `EntryPointOp`, `ExecutionModeOp`, `ExecutionModeIdOp`, `FuncOp`, GLSL clamp/FMA ops, `GlobalVariableOp`, INTEL subgroup block ops, extended arithmetic ops, memory barrier ops, `ModuleOp`, `ReferenceOfOp`, spec constant ops, `VectorShuffleOp`, `SpecConstantOperationOp`, `GLFrexpStructOp`, GL/CL integer-float builtins, shifts, and `VectorTimesScalarOp`.

## Control Flow
Most sections follow an op-local pattern: parse textual assembly into operands/attributes/types, print a compact syntax, and verify SPIR-V-specific constraints. Composite extract/insert use recursive type walking through index attributes. Constant verification recursively matches attributes against arrays and structs. `FuncOp` parsing uses MLIR function-interface helpers, while its verifiers check result count, physical-storage-buffer pointer decorations, entry block types, and return ops. `ModuleOp` verifies that contained operations are SPIR-V ops, entry points reference existing functions and global variables, duplicate entry points are rejected, and external functions use import linkage.

## Dependencies
It depends on `SPIRVOps.h`, `SPIRVOpUtils.h`, `SPIRVParsingUtils.h`, `SPIRVAttributes.h`, `SPIRVDialect.h`, `SPIRVEnums.h`, `SPIRVOpTraits.h`, `SPIRVTypes.h`, `TargetAndABI.h`, MLIR builders/op implementation/function interfaces, and LLVM APInt/APFloat and utility headers.

## Integration Points
This is a primary implementation file for SPIR-V textual IR, verification, canonicalization support, and symbol-table consistency. It interacts with dialect parsing utilities for enum and variable decorations, with `SPIRVDialect.cpp` for materialized constants and attribute validation, and with generated op classes for ODS-defined structure.

## Risks
The file encodes many SPIR-V spec rules, so small changes can affect parser compatibility or verifier strictness broadly. Recursive constant/type verification must keep arrays, structs, vectors, and tensor ARM cases aligned with type definitions. Symbol lookup in modules, globals, entry points, and spec constants is sensitive to nearest symbol-table scope. Some diagnostics and helper assumptions rely on ODS having already enforced basic shape/type constraints.

## Test/build signals
Build catches custom method signature mismatches against generated op declarations. Strong tests include parser/printer round trips, invalid global/module/spec-constant symbol references, memory semantics masks, composite index bounds, function body return validation, physical storage buffer decoration requirements, and constant verification for scalars, vectors, nested arrays, structs, and cooperative matrices.
