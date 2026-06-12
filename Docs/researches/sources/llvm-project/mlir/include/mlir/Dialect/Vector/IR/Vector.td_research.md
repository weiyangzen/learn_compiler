# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/Vector.td

## Purpose
`Vector.td` declares the MLIR Vector dialect and the common TableGen base class for Vector operations.

## Important APIs/Data Structures
`Vector_Dialect` sets the dialect name to `vector`, C++ namespace to `::mlir::vector`, enables the default attribute printer/parser, and declares a constant materializer. Its dependent dialects are `arith::ArithDialect` and `ub::UBDialect`.

`Vector_Op` is the base class for Vector dialect ops. It inherits from `Op<Vector_Dialect, mnemonic, traits>` and adds `extraPoisonClassDeclaration`, defining `kPoisonIndex = -1` for operations that allow poison indices in otherwise positive index ranges.

## Control Flow
There is no runtime control flow. During TableGen generation, operation definitions in `VectorOps.td` inherit `Vector_Op`, thereby picking up dialect ownership and optional poison-index class declarations.

## Dependencies
The file includes `mlir/IR/OpBase.td`. Downstream operation definitions include this file to bind themselves to the Vector dialect.

## Integration Points
`VectorOps.td` and `VectorAttributes.td` include this file. Generated C++ dialect and operation declarations are consumed by `VectorOps.h` and implementation sources.

## Risks
Changing the dialect name or namespace affects textual IR, generated class names, and C++ API users. The shared poison-index constant must remain aligned with verifier/parser semantics for ops such as extract, insert, and shuffle.

## Test/Build Signals
TableGen generation of Vector dialect declarations and parsing/printing of `vector.*` operations are the core signals. Constant materializer behavior is tested indirectly through dialect constant folding.
