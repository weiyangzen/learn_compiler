# Research: sources/llvm-project/mlir/lib/Interfaces/InferTypeOpInterface.cpp

## Purpose
This file implements type and shape inference helpers for operations implementing MLIR infer type interfaces. It also provides `ShapeAdaptor` utilities for reading shape information from types, attributes, or shaped type components.

## Important APIs/data structures
Important APIs include `reifyResultShapes`, `reifyShapeOfResult`, `reifyDimOfResult`, `ShapeAdaptor::{hasRank,getElementType,getDims,getDimSize,getRank,hasStaticShape,getNumElements,dump}`, `ValueShapeRange::{getValueAsShape,getShape}`, `inferReturnTensorTypes`, `verifyInferredResultTypes`, and `reportFatalInferReturnTypesError`.

## Control Flow
Reification helpers dynamically cast to `ReifyRankedShapedTypeOpInterface` and delegate. Debug builds assert that reified result shapes match ranked shaped results. `ShapeAdaptor` switches between `Type`, `DenseIntElementsAttr`, and `ShapedTypeComponents`. Return tensor inference constructs ranked or unranked tensor types from shape components. Verification calls `InferTypeOpInterface::refineReturnTypes`.

## Dependencies
It depends on infer type interfaces, builtin shaped types, matchers for constants, LLVM formatting utilities, and generated interface definitions.

## Integration Points
Dialect ops use these helpers for builders, verifiers, canonicalizations, and shape reification. Shape-producing SSA values can be interpreted as shapes when matched to 1-D dense integer constants.

## Risks
`ShapeAdaptor` assumes callers only request ranked/static information after checking preconditions. Debug assertions catch incorrect reify implementations but release builds depend on implementer correctness.

## Test/build signals
Signals include shape reification tests, inferred return type verifier tests, builder fatal-error paths, and build of `MLIRInferTypeOpInterface`.
