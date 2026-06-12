# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/VectorTransformsBase.td

## Purpose
This TableGen file defines enum attributes used to configure Vector dialect transformation strategies. It is the source for generated C++ enum declarations included by vector rewrite/transformation headers.

## Important APIs/Data Structures
The file defines `VectorTransposeLoweringAttr`, `VectorMultiReductionLoweringAttr`, `VectorContractLoweringAttr`, and `VectorTransferSplitAttr`. Their cases include transpose lowering via elementwise, LLVM intrinsics, 1-D shuffle, and 16x16 shuffle; multi-reduction lowering via inner parallel or inner reduction; contraction lowering via dot, LLVM intrinsics, outer product, or parallel arithmetic; and transfer splitting via none, vector-transfer, linalg-copy, or force-in-bounds.

## Control Flow
There is no runtime control flow. TableGen consumes the enum definitions and emits generated C++ support used by option structs and command-line/pass plumbing.

## Dependencies
The file includes `mlir/IR/EnumAttr.td`. All enum attributes set `cppNamespace = "::mlir::vector"`, so generated types integrate with Vector dialect C++ APIs.

## Integration Points
`VectorRewritePatterns.h` includes generated enum declarations from this TableGen source. `VectorTransformsOptions` stores these enum values to control lowering decisions in vector transformation pipelines.

## Risks
Changing numeric enum values can break serialized attributes, pass options, or downstream code expecting stable values. String spellings such as `eltwise`, `llvmintr`, and `vector-transfer` are user-facing assembly/API surface and should be treated as compatibility-sensitive.

## Test/Build Signals
Build signals are TableGen generation of enum declaration/definition includes. Tests should cover parsing/printing of enum attributes and pass options that map to these enum cases.
