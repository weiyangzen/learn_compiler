# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVMatrixOps.td

## Purpose
Defines SPIR-V matrix operations for MLIR, including matrix-matrix multiplication, outer product, matrix-scalar scaling, matrix-vector and vector-matrix multiplication, and transpose.

## Important APIs/Data Structures
The file introduces predicate traits `SPIRV_MatrixDimMatch` and `SPIRV_MatrixVectorDimMatch`, which compare matrix row/column counts and vector element counts using `spirv::MatrixType` and `VectorType`. Concrete ops are `MatrixTimesMatrix`, `OuterProduct`, `MatrixTimesScalar`, `MatrixTimesVector`, `Transpose`, and `VectorTimesMatrix`.

## Control Flow
There is no control flow. The operations are pure linear algebra transformations. Dimension compatibility is encoded declaratively: matrix multiplication matches left columns to right rows, outer product maps vector lengths to result rows/columns, matrix-vector forms align matrix dimensions to vector sizes, and transpose swaps rows and columns.

## Dependencies
The file includes `SideEffectInterfaces.td` and relies on SPIR-V base classes/types from the surrounding include context. It uses matrix, cooperative matrix, vector, and floating-point type predicates plus `AllElementTypesMatch` and `AllTypesMatch` traits.

## Integration Points
All operations are available for SPIR-V versions 1.0 through 1.6 with the `Matrix` capability. Generated parsers/printers use explicit operand and result type assembly. `MatrixTimesScalar` accepts either regular matrix or cooperative matrix operands/results, so it bridges the matrix and cooperative-matrix type families.

## Risks
Most ops set `hasVerifier = 0`, making the custom predicate traits the main local enforcement mechanism. Matrix row/column terminology is easy to invert because SPIR-V matrix types are column-vector based. `MatrixTimesScalar` includes cooperative matrices while other operations generally use regular matrices, which can surprise consumers assuming one matrix family. Type element matching must preserve floating-point component consistency.

## Test/Build Signals
Build should generate matrix op classes with dimension predicate verifier code. Tests should cover compatible and incompatible dimensions, transpose row/column swapping, matrix-vector and vector-matrix result shapes, matrix-scalar cooperative matrix handling, `Matrix` capability availability, and parse/print round trips for explicit matrix types.
