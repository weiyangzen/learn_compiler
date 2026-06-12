# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMDialect.td

## Purpose

`LLVMDialect.td` defines the LLVM dialect record used by ODS. It establishes dialect identity, generated behavior, known attribute names, verification hooks, type parsing/printing hooks, and type compatibility caching.

## Important APIs and Data Structures

- `LLVM_Dialect` has name `llvm` and C++ namespace `::mlir::LLVM`.
- Enables constant materialization, default attribute parser/printer, and verification of region argument, region result, and operation attributes.
- Declares canonical names for target/data-layout/module/function/parameter attributes.
- Declares `verifyDataLayoutString`, `isCompatibleType`, `parseType`, and `printType`.
- Contains private helpers for parameter-attribute verification, type/attribute registration, and a thread-local compatible-type cache.

## Control Flow

TableGen generates the dialect class declaration from this record. At runtime, the dialect registers types and attributes, verifies LLVM-specific operation and region attributes, parses/prints LLVM dialect types, and caches compatibility checks for deeply nested LLVM aggregate types.

## Dependencies

The file includes `mlir/IR/DialectBase.td`. The generated dialect class depends on implementation code for declared methods and on LLVM dialect type and attribute definitions.

## Integration Points

Generated operations, attributes, types, interfaces, and conversions all refer to `LLVM_Dialect`. The named attribute helpers are used by conversions, passes, and verifiers to avoid spelling drift for LLVM target, data layout, parameter, metadata, and module-level attributes.

## Risks

Attribute-name helpers are part of the dialect contract; changing spellings can break textual IR and lowering pipelines. Type compatibility caching must not accept invalid types or stale context-sensitive assumptions. Parameter-attribute verification must track LLVM IR semantics closely.

## Test and Build Signals

Build signals include generated dialect declaration and successful implementation linkage. Test signals include dialect loading, type parser/printer round trips, data layout verification diagnostics, parameter attribute verification, operation/region attribute verification, and compatible-type cache behavior on nested aggregate types.
