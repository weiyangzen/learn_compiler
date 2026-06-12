# Research: sources/llvm-project/mlir/lib/Conversion/MathToEmitC/MathToEmitCPass.cpp

## Purpose
This file implements the pass wrapper that applies Math-to-EmitC rewrite patterns to an operation.

## Important APIs/data structures
`ConvertMathToEmitC` derives from the generated `ConvertMathToEmitCBase`. Its `runOnOperation` configures a `ConversionTarget`, a `RewritePatternSet`, and invokes `populateConvertMathToEmitCPatterns` with the pass option `languageTarget`.

## Control flow
The pass marks `emitc::CallOpaqueOp` legal and marks a fixed set of Math ops illegal. It populates the pattern set and applies partial conversion to the current operation. Failure to convert any illegal op signals pass failure.

## Dependencies
The file depends on the MathToEmitC pass and pattern headers, EmitC and Math dialect definitions, MLIR pass infrastructure, dialect conversion, and generated pass definitions from `mlir/Conversion/Passes.h.inc`.

## Integration points
The generated pass definition integrates this implementation into MLIR's conversion pass registry. It delegates all actual op rewriting to `MathToEmitC.cpp`, making the pass a composition and legality boundary.

## Risks
The illegal-op list is manually maintained and does not include every op registered by the pattern population function; notably `math::RoundEvenOp` has a pattern but is not marked illegal here. Since this is partial conversion, any math ops not listed as illegal may remain after the pass even when a pattern exists. The pass only marks `emitc.call_opaque` legal explicitly, relying on partial conversion to tolerate unrelated existing ops.

## Test/build signals
Pass tests should run through generated pass registration, check `languageTarget` effects, and assert failure when listed illegal ops cannot be rewritten due to unsupported types. A useful regression test would include `math.roundeven` to document whether it is intended to be converted by this pass.
