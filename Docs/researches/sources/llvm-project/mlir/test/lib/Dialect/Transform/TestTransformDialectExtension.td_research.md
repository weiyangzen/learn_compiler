# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/TestTransformDialectExtension.td

## Purpose
This TableGen file declares Transform dialect test extension attributes, types, and operations used to exercise transform interfaces, handle/param typing, memory effects, pattern descriptors, and normal-form checks.

## Important APIs/Data Structures
It defines normal-form attrs, `TestDialectOp` handle type, `TestDialectParam` param type, and many `transform.test_*` ops. Traits/interfaces include `TransformOpInterface`, `TransformEachOpTrait`, `FunctionalStyleTransformOpTrait`, `MatchOpInterface`, `MemoryEffectsOpInterface`, and descriptor interfaces.

## Control Flow
TableGen generates C++ declarations and definitions. Many ops declare custom C++ `apply`, `applyToOne`, verifier, effect, or descriptor methods implemented in `TestTransformDialectExtension.cpp`.

## Dependencies
It includes side-effect interfaces, attr/type bases, op bases, Transform dialect/interface definitions, match interfaces, and PDL types.

## Integration Points
CMake generates `.inc` files consumed by the extension header and implementation. The declarations become injected operations in the Transform dialect extension.

## Risks
Method declarations must match C++ implementations exactly. Memory-effect and result type declarations encode verifier expectations, so small ODS changes can invalidate transform tests.

## Test and Build Signals
Build signal is successful `mlir-tblgen` generation and C++ compilation. Lit tests parse these ops/attrs/types and validate transform execution diagnostics.
