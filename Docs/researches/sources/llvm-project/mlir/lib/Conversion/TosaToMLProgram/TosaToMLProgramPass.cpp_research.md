# Research: sources/llvm-project/mlir/lib/Conversion/TosaToMLProgram/TosaToMLProgramPass.cpp

## Purpose
This file defines the pass that legalizes TOSA variable operations to the MLProgram dialect while leaving unrelated operations untouched.

## Important APIs/data structures
The pass class is `TosaToMLProgram`, derived from generated `impl::TosaToMLProgramBase`. It uses `RewritePatternSet`, `ConversionTarget`, `applyPartialConversion`, and `populateTosaToMLProgramConversionPatterns`.

## Control Flow
`runOnOperation` creates a conversion target for the current module, marks `tosa::VariableOp`, `tosa::VariableReadOp`, and `tosa::VariableWriteOp` illegal, and marks unknown operations dynamically legal. It then populates rewrite patterns and applies partial conversion to the module, signaling failure if illegal variable ops remain.

## Dependencies
The pass depends on MLProgram IR, TOSA IR, pattern rewriting, pass manager support, and dialect conversion.

## Integration Points
This pass is a module-level conversion because TOSA variables become MLProgram globals. It can be composed with other TOSA lowering passes that operate on function bodies.

## Risks
Unknown operations are legal, so the pass only enforces conversion of the three variable-related ops. If future TOSA variable-like operations are added, the illegal-op list and patterns must be extended together.

## Test/build signals
Tests should confirm pass success on variable/read/write conversion, failure when a variable op is malformed or unmatched, and preservation of unrelated module and function operations.
