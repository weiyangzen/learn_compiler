# Research: sources/llvm-project/mlir/include/mlir-c/IR.h

## Purpose
This is the core MLIR C API header for IR manipulation. It exposes opaque handles and functions for contexts, dialects, locations, modules, operations, regions, blocks, values, types, attributes, identifiers, and symbol tables.

## Important APIs/Data Structures
- Opaque handles include `MlirContext`, `MlirDialect`, `MlirDialectRegistry`, `MlirOperation`, `MlirRegion`, `MlirBlock`, `MlirValue`, `MlirType`, `MlirAttribute`, `MlirModule`, and printing/bytecode support handles.
- `MlirNamedAttribute` pairs an identifier with an attribute.
- `MlirOperationState` accumulates operation construction data and owns added regions until `mlirOperationCreate`.
- Dialect registration is standardized through `MlirDialectHandle` and `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION`.
- Traversal and mutation APIs cover operation walking, regions, blocks, operands, successors, attributes, symbol tables, printing, parsing, bytecode emission, and use replacement.

## Control Flow
A typical client creates a context, registers/loads dialects, parses or constructs modules/operations, mutates regions/blocks/operands/attributes, verifies or prints IR, then destroys owned modules, operations, contexts, registries, and heap-allocated printing state. Ownership transfers are explicit in construction, insertion, removal, and destruction APIs.

## Dependencies
It includes standard boolean/integer headers and `mlir-c/Support.h`. Many functions assume MLIR core IR classes and storage uniquing behind opaque C handles.

## Integration Points
Every other MLIR C API header builds on this file. Dialect-specific C headers use its dialect registration macro, transformation APIs use its operation/value handles, and target APIs consume modules or operations declared here.

## Risks
Ownership is mixed: some handles own objects, while many only reference context-owned or IR-owned storage. Deprecated attribute APIs coexist with newer inherent/discardable attribute APIs. Result type inference can make operation creation fail. Some queries assert when called on the wrong value kind.

## Test/Build Signals
Core C API tests should cover context lifecycle, dialect loading, module parsing, operation construction, region/block ownership transfer, printing and bytecode writing, verification, symbol table operations, and null/equality/hash helpers.
