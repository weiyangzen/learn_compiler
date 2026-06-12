# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/VectorOps.h

## Purpose
`VectorOps.h` is the public C++ header for the Vector dialect operations, generated operation classes, attributes, and shared helper APIs. It bridges generated TableGen definitions with handwritten utility functions used by transformations and verifiers.

## Important APIs/Data Structures
The header includes generated enum and attribute classes, then declares Vector utility APIs. Important types include `ConstantMaskKind`, `BroadcastableToResult`, and `VectorDim`. Important functions include `buildTerminatedBody`, `isBroadcastableTo`, pattern population helpers, `getVectorSubscriptType`, `getVectorSubscriptAttr`, `getVectorReductionOp`, `getTransferMinorIdentityMap`, transfer alias/disjointness checks, `makeArithReduction`, iterator predicates, integer/value conversion helpers, `getConstantVscaleMultiplier`, mask-type inference, `createMaskOpRegion`, `maskOperation`, and `selectPassthru`.

Generated operation classes are included via `VectorDialect.h.inc` and `VectorOps.h.inc`.

## Control Flow
Client code includes this header to construct Vector ops, query traits and helper functions, and populate rewrite patterns. The helper declarations split into canonicalization/population functions, transfer-memory reasoning, reduction construction, broadcast checking, and masking utilities.

## Dependencies
The header depends on arith, Vector masking interfaces, bytecode, affine maps, builtin types, op definitions, pattern rewriting, alignment/control-flow/destination-style/indexing/memory/vector/view interfaces, and LLVM utility headers.

## Integration Points
This is a central include for Vector dialect implementations, transformations, conversion passes, and analyses. It provides generated operation declarations from `VectorOps.td`, generated attributes from `VectorAttributes.td`, and utility hooks used by lowerings and canonicalizers.

## Risks
Because this is a broad public header, dependency changes can significantly affect compile times and downstream build breakage. Helper semantics such as transfer disjointness, mask inference, and broadcast legality must remain synchronized with operation verifiers and TableGen documentation.

## Test/Build Signals
Build signals include successful inclusion of all generated Vector headers and compilation of downstream Vector libraries. Behavioral signals come from operation verifier tests, canonicalization tests, transfer dependence tests, and masking/lowering tests.
