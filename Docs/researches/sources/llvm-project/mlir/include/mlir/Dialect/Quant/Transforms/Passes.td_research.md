# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/Transforms/Passes.td

## Purpose
Declares Quant transform passes and their command-line names, scopes, summaries, descriptions, and dependent dialects.

## Important APIs/Data Structures
Defines `LowerQuantOps` on `func::FuncOp`, `NormalizeQuantTypes` on `func::FuncOp`, and `StripFuncQuantTypes` on any operation. Dependencies include arithmetic, linalg, quant, shape, tensor, and func dialects depending on the pass.

## Control Flow
`LowerQuantOps` lowers `quant.qcast`/`quant.dcast` into core dialect computations with `quant.scast` storage boundaries. `NormalizeQuantTypes` rewrites sub-channel types to per-axis or per-tensor forms where possible. `StripFuncQuantTypes` changes function signatures to storage types and inserts `quant.scast` in entry blocks.

## Dependencies
Depends on MLIR pass TableGen base definitions and the dialects named in each pass.

## Integration Points
Feeds generated pass declarations used by `Passes.h` and pass implementation files. Also documents public pipeline names.

## Risks
Pass-dependent dialect lists must include all operations materialized by rewrites. Signature-stripping affects public ABI-like function types and must keep entry casts and call sites coherent.

## Test/Build Signals
Generated pass declarations/docs are build signals. Lit tests should invoke each pass by name and check lowerings, type normalization examples, and function header rewrites.
