# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/EmitC.h

## Purpose
This header declares C registration, type, attribute, and pass APIs for the EmitC dialect.

## Important APIs/Data Structures
It registers `EmitC`/`emitc`, defines `MlirEmitCCmpPredicate`, and exposes APIs for EmitC array, lvalue, opaque, pointer, ptrdiff_t, signed size_t, and size_t types. It also declares comparison-predicate and opaque attributes with predicates, constructors, names, value accessors, and type IDs.

## Control Flow
C clients register/load the dialect, construct EmitC-specific types and attributes, inspect predicate/opaque attribute values, and include generated transform pass declarations from the trailing `.inc` file.

## Dependencies
Dependencies are `mlir-c/IR.h`, `mlir-c/Support.h`, and `mlir/Dialect/EmitC/Transforms/Passes.capi.h.inc`.

## Integration Points
It integrates C-like type/attribute modeling and EmitC transform passes into C API clients.

## Risks
Risks include invalid array shape pointers, opaque string lifetime assumptions, enum value drift if clients hard-code predicates, and generated pass include availability.

## Test/Build Signals
Build signals are successful exported declarations and generated pass include resolution. Tests should construct each EmitC type family and round-trip comparison/opaque attributes.
