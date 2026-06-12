# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/LinalgMatchOps.h

## Purpose
This header exposes generated C++ declarations for Linalg structured match ops in the Transform dialect and defines a C++ trait helper used by structured predicate ops.

## Important APIs/Data Structures
The local API is `detail::verifyStructuredOpPredicateOpTrait(Operation *, Value)` and the template trait `StructuredOpPredicateOpTrait<OpTy>`. The trait statically requires `SingleOpMatcherOpTrait` and verifies that the predicate applies to the operand handle in the required structured-match context.

The header includes generated op classes through `LinalgMatchOps.h.inc`.

## Control Flow
When generated match predicate operations are verified, the trait calls the shared detail verifier. This ensures predicates are placed and wired correctly, typically inside `transform.match.structured`.

## Dependencies
It depends on `mlir/Dialect/Linalg/IR/Linalg.h`, Transform dialect attributes, and match interfaces. The generated include depends on `LinalgMatchOps.td` and `LinalgTransformEnums.td`.

## Integration Points
The trait is referenced by TableGen through `StructuredPredicate` in `LinalgMatchOps.td`. The generated operation classes are used by the Transform dialect extension registration and by transform IR parsers/executors.

## Risks
Trait verification is part of the structural safety of match scripts. If it is too permissive, predicate ops may be used outside a checked structured-op context; if too strict, valid transform scripts fail verification. Generated include consistency is also critical.

## Test/Build Signals
Compilation verifies generated declarations and trait references. Tests should cover valid nested structured predicates, invalid placement, operand handle arity failures, and parser/printer round trips for generated match ops.
