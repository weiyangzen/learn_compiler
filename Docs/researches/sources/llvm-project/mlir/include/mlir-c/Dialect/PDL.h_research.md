# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/PDL.h

## Purpose
This header declares C registration and type APIs for the PDL dialect.

## Important APIs/Data Structures
It registers `PDL`/`pdl` and exposes predicates, type IDs, constructors, names, and accessors for PDL attribute, operation, range, type, and value types. It also includes broad predicates for PDL type families.

## Control Flow
C clients register/load PDL and construct or inspect the types used to represent pattern-matching values, attributes, operations, ranges, and types.

## Dependencies
Dependencies are `mlir-c/IR.h`.

## Integration Points
It integrates PDL pattern IR with C API clients that need to parse, inspect, or construct PDL-typed IR.

## Risks
Risks include confusing PDL meta-types with the payload IR types they describe and using `PDLRangeType` with an invalid element type.

## Test/Build Signals
Build signals are exported declarations and dialect-registration macro expansion. Tests should construct each PDL type and verify predicates/accessors.
