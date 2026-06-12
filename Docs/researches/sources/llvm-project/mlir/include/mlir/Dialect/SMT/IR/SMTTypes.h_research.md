# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTTypes.h

## Purpose
This header exposes the SMT dialect type classes and type predicate helpers to C++ users. It is the public include for generated SMT type definitions.

## Important APIs/Data Structures
The main API comes from `GET_TYPEDEF_CLASSES` and `SMTTypes.h.inc`, which declare generated classes such as `BoolType`, `IntType`, `BitVectorType`, `ArrayType`, `SMTFuncType`, and `SortType`. The hand-written helper declarations `isAnySMTValueType(Type)` and `isAnyNonFuncSMTValueType(Type)` support TableGen constraints and C++ checks for legal SMT value types.

## Control Flow
There is no runtime control flow in the header. The helper functions are declared here and implemented elsewhere. Generated type classes provide storage, accessors, builders, parsers/printers, and verifiers according to `SMTTypes.td`.

## Dependencies
The header includes MLIR builtin types and generic type support, then includes generated `SMTTypes.h.inc`. It depends on the TableGen type definition target being available before C++ compilation.

## Integration Points
Operation definitions in `SMTOps.td`, `SMTIntOps.td`, and `SMTBitVectorOps.td` use the generated type classes and predicates declared here. C++ passes, visitors, translations, and dialect implementations include this header to match and build SMT types. The helper predicates are directly referenced by TableGen constraints `AnySMTType` and `AnyNonFuncSMTType`.

## Risks
The helper predicates define the boundary of "SMT value type"; mistakes there affect verifier acceptance across many operations. Function types are first-class SMT types for declarations/application but excluded from many term positions, so the non-function predicate must stay aligned with SMT-LIB first-order restrictions. Generated type API changes can break downstream C++ code.

## Test/Build Signals
Successful generation and inclusion of `SMTTypes.h.inc` is the primary build signal. Type parser/printer tests for `!smt.bool`, `!smt.int`, `!smt.bv`, arrays, functions, and uninterpreted sorts validate the generated classes. Operation verifier tests indirectly validate the helper predicates.
