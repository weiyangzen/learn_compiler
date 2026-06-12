# Research: sources/llvm-project/mlir/include/mlir-c/BuiltinAttributes.h

## Purpose
This header declares the C API for MLIR builtin attributes.

## Important APIs/Data Structures
It covers null attributes, location attributes, affine-map attributes, arrays, dictionaries, floats, integers including wide APInt word access, bools, integer sets, opaque/string/symbol/type/unit attributes, elements attributes, dense array attributes, dense elements attributes, sparse elements attributes, dense resource elements attributes, strided layout attributes, and name/type-ID accessors for many builtin attribute classes.

## Control Flow
Clients create context-owned attributes, classify them with `mlirAttributeIsA*` predicates, inspect element counts or payload values, and use checked constructors where invalid type/value combinations should report diagnostics instead of asserting. The header is declarative; iteration patterns are exposed through count-and-index accessors and callback-style data transfer for raw buffers.

## Dependencies
Dependencies are `mlir-c/AffineMap.h`, `mlir-c/IR.h`, `mlir-c/IntegerSet.h`, and `mlir-c/Support.h`.

## Integration Points
It integrates with nearly every C API consumer because attributes are the common metadata carrier for operations, types, dialect-specific APIs, and Python interop. It also bridges affine maps and integer sets into attribute form.

## Risks
Risks include calling accessors on the wrong attribute kind, assuming returned string/raw-data references outlive their owning context, mismatching element type and raw buffer representation for dense attributes, and mishandling wide integer word order or signedness.

## Test/Build Signals
Build signals are many `MLIR_CAPI_EXPORTED` declarations under one header guard. Tests should cover representative creation, predicate, accessor, checked-constructor failure, dense data layout, and round-trip printing through the core IR API.
