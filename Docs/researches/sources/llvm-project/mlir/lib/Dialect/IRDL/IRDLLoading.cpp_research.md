# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/IRDLLoading.cpp

## Purpose
Loads IRDL declarations from a module into MLIR dynamic dialects, dynamic operations, dynamic types, and dynamic attributes with generated verifier functions.

## Important APIs/data structures
Important functions include `loadDialects`, `createVerifier`, `irdlOpVerifier`, `irdlRegionVerifier`, `irdlAttrOrTypeVerifier`, `getSegmentSizes`, `loadOperation`, `getAttrOrTypeVerifier`, `checkCorrectAnyOf`, and preallocation helpers for dynamic type/attribute definitions. Core data structures include `ConstraintVerifier`, `DynamicDialect`, `DynamicOpDefinition`, `DynamicTypeDefinition`, and `DynamicAttrDefinition`.

## Control Flow
Loading first validates `any_of` constraints, creates empty dynamic dialects, preallocates type and attribute definitions to establish TypeIDs, installs type/attribute verifiers, registers dynamic operations with operation and region verifiers, then registers dynamic types and attributes into their dialects. Operation verification checks segment sizes, required attributes, operand/result type constraints, and regions.

## Dependencies
Depends on IRDL IR/interfaces/symbols/verifiers, builtin modules, extensible dialect support, operation support, and LLVM STL extras.

## Integration Points
This is the main runtime bridge from declarative IRDL modules to usable MLIR dynamic dialect definitions. It is consumed by clients that call `mlir::irdl::loadDialects(ModuleOp)`.

## Risks
Segment-size inference relies on `operandSegmentSizes` and `resultSegmentSizes` when more than one optional or variadic group exists. The `checkCorrectAnyOf` implementation is security-critical for greedy verifier determinism; it should be tested carefully because mistakes there can make order-sensitive constraints appear valid.

## Test/build signals
Tests should cover dynamic op/type/attribute registration, recursive type/attribute references, segment sizes, missing required attributes, region constraints, invalid `any_of`, and verifier diagnostics.
