# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSCF/TosaToSCF.cpp

## Purpose
This file implements rewrite patterns that lower TOSA control-flow operations and scatter into SCF and Tensor operations.

## Important APIs/data structures
The key patterns are `IfOpConverter`, `ScatterOpConverter`, and `WhileOpConverter`. Helpers `inlineIfCase` and `inlineWhileCase` clone TOSA graph regions into SCF regions and replace TOSA `YieldOp` terminators with `scf.yield` or `scf.condition`.

## Control Flow
`IfOpConverter` extracts the scalar condition from a tensor, creates `scf.if`, inlines then/else graph regions, remaps block arguments to TOSA inputs, and replaces the original op with SCF results. `WhileOpConverter` creates `scf.while`, creates before/after blocks, and inlines condition/body graphs. `ScatterOpConverter` builds nested SCF loops over TOSA `N` and `W`, extracts indices, slices from the input tensor, and inserts slices into the accumulator tensor.

## Dependencies
The file depends on SCF, Tensor, TOSA IR, and pattern rewriting. It also uses Arith operations such as index constants and index casts through included dialect headers available in the broader build.

## Integration Points
`TosaToSCFPass.cpp` installs these patterns and marks the relevant TOSA ops illegal. Lowering TOSA control flow to SCF makes the IR more compatible with downstream structured control-flow and bufferization pipelines.

## Risks
Region cloning must preserve dominance and correctly replace TOSA terminators. TOSA conditions are tensor-wrapped booleans, so scalar extraction is required. Scatter lowering assumes ranked tensor operands and implements a specific slice/update interpretation.

## Test/build signals
Tests should cover if/while region argument remapping, condition extraction, yielded values, scatter with dynamic dimensions, and rejection of unranked scatter operands.
