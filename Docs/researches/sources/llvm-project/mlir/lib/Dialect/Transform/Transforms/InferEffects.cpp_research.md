# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Transforms/InferEffects.cpp

## Purpose
Implements a pass that infers side-effect argument annotations for function-like transform operations, marking arguments as consumed or read-only based on body uses.

## Important APIs/data structures
`inferSideEffectAnnotations` is the central helper. It operates on `TransformOpInterface` plus `FunctionOpInterface` operations and writes `TransformDialect::kArgConsumedAttrName` or `kArgReadOnlyAttrName` unit attributes on function arguments. It uses `transform::getConsumedBlockArguments` to discover consumed block arguments.

## Control Flow
The pass walks all operations under the current operation. Non-transform ops, non-function ops, and external functions are ignored. Multi-block function bodies produce an error because only single-block analysis is supported. For each supported function argument, the pass sets the consumed or read-only annotation.

## Dependencies
Depends on transform dialect constants, transform interfaces, function interfaces, generated pass definitions, and LLVM dense sets.

## Integration Points
This pass prepares named transform symbols for later verification and interpretation by materializing explicit effect annotations. It is relevant when transform scripts omit manual side-effect argument attributes.

## Risks
Only single-block function bodies are supported. The analysis assumes unannotated symbol inclusion would already be rejected by verification, so it does not recursively infer through nested symbol calls.

## Test/build signals
Tests should check attribute insertion on consumed and read-only arguments, skipped external functions, and pass failure for multi-block function-like transform operations. Build depends on generated pass declarations from `Passes.h.inc`.
