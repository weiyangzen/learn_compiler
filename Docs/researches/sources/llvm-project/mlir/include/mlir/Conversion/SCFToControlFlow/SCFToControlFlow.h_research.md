# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToControlFlow/SCFToControlFlow.h

## Purpose

`SCFToControlFlow.h` declares the pass and pattern-population API for lowering structured control flow operations to branch-oriented ControlFlow dialect operations.

## Important APIs and Data Structures

The generated pass declaration is selected with `GEN_PASS_DECL_SCFTOCONTROLFLOWPASS`. The explicit API is `populateSCFToControlFlowConversionPatterns(RewritePatternSet &patterns)`. `Pass` and `RewritePatternSet` are the main referenced structures.

## Control Flow

A conversion pass or caller populates a `RewritePatternSet`, then applies dialect conversion to rewrite SCF constructs into CFG branch operations. `Passes.td` declares the pass argument `convert-scf-to-cf`, a ControlFlow dialect dependency, and an `allow-pattern-rollback` option.

## Dependencies

The header depends on `<memory>` and `Passes.h.inc`. Semantically it depends on SCF input operations, ControlFlow output operations, rewrite patterns, and pass infrastructure.

## Integration Points

This lowering is commonly used when moving from structured MLIR control flow toward lower-level CFG-based dialects. It feeds later conversions such as ControlFlow-to-LLVM or other backend-specific CFG lowerings.

## Risks

Structured region semantics, yielded values, loop-carried values, and dominance must be preserved when converted to branches and block arguments. Option changes around pattern rollback can affect conversion performance and failure behavior.

## Test and Build Signals

Build signals include successful generation of the pass declaration and linking of pattern implementations. Test signals include SCF `if`, `for`, `while`, and related constructs lowering to legal ControlFlow IR with correct block arguments and branch targets.
