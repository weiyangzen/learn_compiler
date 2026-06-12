# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/LinalgMatchOps.td

## Purpose
This TableGen file defines Transform dialect operations that match and inspect Linalg structured operations. It provides structured matching containers, predicates, dimension/operand/result capture operations, and a structured-match terminator.

## Important APIs/Data Structures
`transform.match.structured` is the container op. It matches a single payload op implementing `LinalgOpInterface`, runs nested predicate/match ops, and forwards selected payload associations through `match.structured.yield`.

Predicate and capture ops include `match.structured.body`, `match.structured.classify_contraction_dims`, `match.structured.classify_convolution_dims`, `match.structured.dim`, `match.structured.elemental_bitwidth`, `match.structured.input`, `match.structured.init`, `match.structured.num_inputs`, `match.structured.num_inits`, `match.structured.rank`, and `match.structured.result`. Shared traits include `StructuredPredicate`, `SingleOpMatcher`, and `MatchOpInterface`.

## Control Flow
A transform script passes a handle to `match.structured`. The op checks that the handle maps to exactly one structured payload operation, then executes its body predicates in order. Failures either propagate or are suppressed depending on `failure_propagation_mode`; definite failures always propagate. Successful nested captures are yielded to the parent result handles/parameters.

Dimension and operand matchers interpret `all`, explicit indexes, and inverted `except`-style lists, with negative indexes counted from the end. Operand matchers can bind payload values, defining ops, or affine-map parameters depending on result type.

## Dependencies
The file includes Linalg transform enums, Transform match interfaces, Transform attributes/types/dialect definitions, and side-effect interfaces. Custom assembly relies on `SemiFunctionType` and `TransformMatchDims` parsers/printers declared elsewhere in the transform op support.

## Integration Points
These ops are the query layer for Linalg transform scripts. They feed parameters and handles into tiling, packing, vectorization, fusion, and other structured transform ops. They also integrate with generated C++ op classes included by `LinalgMatchOps.h`.

## Risks
Failure propagation semantics are subtle and externally visible to transform scripts. Negative indexing and inverted lists are easy to mishandle. `classify_convolution_dims` declares many returned parameters, so result ordering is a compatibility contract. Operand capture changes can break scripts that expect a value handle versus op handle versus affine-map parameter.

## Test/Build Signals
Signals include TableGen generation, parser/printer tests for all custom syntaxes, verifier tests for invalid predicate placement and malformed dimension lists, and transform interpreter tests that cover success, silenceable failure, suppressed failure, and captured handle/parameter associations.
