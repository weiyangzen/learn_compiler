# Research: sources/llvm-project/mlir/include/mlir-c/AffineMap.h

## Purpose
This header exposes MLIR affine maps through the C API.

## Important APIs/Data Structures
It defines opaque `MlirAffineMap` and declares constructors for empty, zero-result, explicit-result, constant, multidimensional identity, minor identity, and permutation maps. It also declares equality, null-check, print/dump, predicates for identity/empty/constant/permutation forms, accessors for dimensions/symbols/results/inputs, submap extraction, replacement, and unused-symbol compression.

## Control Flow
Clients obtain context-owned map objects, inspect their shape and results, derive submaps or replacements, and pass callbacks to collect compressed maps. The only inline control flow is a null-pointer check.

## Dependencies
Dependencies are `mlir-c/AffineExpr.h` and `mlir-c/IR.h`.

## Integration Points
It integrates with affine-expression APIs for map results and replacements, with builtin attributes that wrap affine maps, and with dialect APIs such as Linalg and SparseTensor that expose affine maps in C.

## Risks
Risks include invalid permutation arrays, out-of-range result positions, assuming zero-result submaps return non-null, and mismatched normalized dimensions/symbols when compressing unused symbols.

## Test/Build Signals
Build signals are exported C declarations and header guard coverage. Tests would construct representative maps, verify predicates and counts, print maps, and exercise submap/compression callbacks.
