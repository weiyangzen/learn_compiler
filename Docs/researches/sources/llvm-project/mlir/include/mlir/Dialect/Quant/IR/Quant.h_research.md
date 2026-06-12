# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/Quant.h

## Purpose
Public umbrella C++ header for Quant dialect operations and dialect registration.

## Important APIs/Data Structures
Includes core MLIR attributes, builders, builtin types, dialect/op definition support, type inference, side-effect interfaces, and generated `QuantOpsDialect.h.inc`/`QuantOps.h.inc`. It forward declares `QuantizedType`, `UniformQuantizedType`, and `UniformQuantizedPerAxisType`.

## Control Flow
No runtime control flow is defined here. The header establishes generated declaration inclusion order: dialect first, then op classes via `GET_OP_CLASSES`.

## Dependencies
Depends on Quant TableGen output and MLIR core IR/interfaces. It also includes LLVM math helpers used by Quant APIs.

## Integration Points
Included by Quant implementation files, transform passes, and consumers constructing or matching `quant.qcast`, `quant.dcast`, and `quant.scast`.

## Risks
Forward declarations must remain consistent with `QuantTypes.h`. Generated include mismatches usually fail at compile time, while stale operation declarations can break downstream pattern code.

## Test/Build Signals
Successful compilation of Quant IR and transform sources is the main signal. Parser/printer and verifier tests for Quant ops indirectly validate the generated classes exposed here.
