# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaUtilOps.td

## Purpose
Defines TOSA utility operations that support code generation and structured regions but are not formal TOSA specification operators.

## Important APIs/Data Structures
`Tosa_ApplyScaleOp` is a scalar/vector/tensor-mappable rescale helper. It takes integer-like `value`, `multiplier`, integer-8-like `shift`, and `Tosa_RoundingModeAttr`, producing an integer-like `output`. It declares `VectorUnrollOpInterface` and an extra `getShapeForUnroll` method.

`Tosa_YieldOp` is the terminator for TOSA structured control-flow regions. It has variadic `Tosa_Tensor` operands and no results, with terminator and pure traits.

## Control Flow
`apply_scale` is generated as a normal operation with custom assembly and optional vector unrolling support. `yield` terminates TOSA `cond_if` and `while_loop` regions and passes yielded values back to enclosing control-flow ops.

## Dependencies
The file includes MLIR op base, side-effect, loop-like, vector interfaces, TOSA interfaces, `TosaTypesBase.td`, and `TosaOpBase.td`.

## Integration Points
`TosaOps.td` includes this file, so the utility ops are part of generated TOSA operation classes. `yield` is referenced by `SingleBlockImplicitTerminator<"YieldOp">` in TOSA control-flow ops. `apply_scale` supports lowering and decomposition of quantized arithmetic such as rescale, convolution, matmul, pooling, and multiply.

## Risks
Although `apply_scale` is a utility op, changing its operands or rounding attribute affects quantized lowering paths. `yield` must remain compatible with region terminator expectations for control-flow ops. Since utility ops are not formal spec operators, pipelines targeting strict TOSA may need to lower or eliminate them before final validation.

## Test/Build Signals
Signals include TableGen op generation, parser/printer tests for custom `apply_scale` syntax, vector unroll tests, and control-flow verifier/parser tests ensuring `tosa.yield` terminates TOSA regions correctly.
