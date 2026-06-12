# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToMLProgram/TosaToMLProgram.h

## Purpose

This header declares the TOSA-to-MLProgram conversion pass and pattern population API for TOSA variable-like operations.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_TOSATOMLPROGRAM`. The public pattern API is `tosa::populateTosaToMLProgramConversionPatterns(RewritePatternSet *)`.

## Control Flow

Clients include the generated pass declaration or populate patterns directly. `Passes.td` defines `tosa-to-mlprogram` as a `ModuleOp` pass that lowers TOSA variable operator operations to MLProgram equivalents.

## Dependencies

The header includes `mlir/Pass/Pass.h` and `mlir/Transforms/DialectConversion.h`. Semantic dependencies include TOSA, MLProgram, rewrite patterns, and module-level pass infrastructure.

## Integration Points

This conversion plugs into TOSA pipelines for program-state or variable operations that are not naturally handled by Arith, Tensor, SCF, or Linalg conversions.

## Risks

The header currently defines the generated macro but does not include `Passes.h.inc` in the shown file, so declaration generation depends on include sequencing or implementation conventions. Variable semantics must preserve state, initialization, and symbol behavior when moved to MLProgram.

## Test and Build Signals

Build signals include successful generation/use of the TOSA-to-MLProgram pass declaration in clients. Test signals include TOSA variable operations converted to MLProgram operations at module scope.
