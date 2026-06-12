# Research: sources/llvm-project/mlir/lib/Dialect/Shape/Transforms/ShapeToShapeLowering.cpp

## Purpose
This pass performs an intra-Shape-dialect lowering that rewrites higher-level Shape operations into more primitive Shape operations. Its current implemented rewrite lowers `shape.num_elements` to `shape.reduce`.

## Important APIs/data structures
`NumElementsOpConverter` is an `OpRewritePattern<shape::NumElementsOp>`. It materializes an initial value of one using the dialect's constant materializer, creates a `shape.reduce` over the input shape, builds the reduce body, multiplies the current extent and accumulator with `shape.mul`, yields the product, and replaces the original `shape.num_elements`.

`ShapeToShapeLowering` is the generated pass wrapper. The public `populateShapeRewritePatterns` helper registers the converter.

## Control Flow
During `runOnOperation`, the pass creates a rewrite set, populates it, and configures a `ConversionTarget` where Arith and Shape dialects are legal but `NumElementsOp` is illegal. It then applies partial conversion. Each conversion constructs the reduce body at the end of the newly created block and returns the reduce result.

## Dependencies
The file depends on generated Shape pass declarations, Arith, Func, Shape IR, builders, pattern matching, and dialect conversion. The converter relies on `ShapeDialect::materializeConstant` from `Shape.cpp` to create a type-correct one constant for either `index` or `!shape.size` results.

## Integration Points
This pass prepares Shape IR for later lowerings that know how to handle `shape.reduce` but not `shape.num_elements`. The pattern population function can also be used by composite conversion pipelines.

## Risks
The generated reduce multiplies block arguments 1 and 2, so it depends on `ReduceOp::build` maintaining the body argument convention: index, extent, accumulator. The pass only lowers `shape.num_elements`; any additional high-level Shape ops must be added explicitly. If constant materialization fails for a future result type, the converter would dereference a null operation.

## Test/build signals
Tests should verify that `shape.num_elements` disappears after the pass, that the produced `shape.reduce` has a valid body and result type, and that both `index` extent tensors and `!shape.shape` inputs produce correct constants and multiplication types. Build depends on `MLIRShapeTransformsIncGen`.
