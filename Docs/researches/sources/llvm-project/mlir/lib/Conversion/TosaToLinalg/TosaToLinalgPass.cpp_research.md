# Research: sources/llvm-project/mlir/lib/Conversion/TosaToLinalg/TosaToLinalgPass.cpp

## Purpose
This file defines the generic TOSA-to-Linalg pass and the registered `tosa-to-linalg-pipeline`. It orchestrates decompositions, shape inference, broadcast preparation, named lowering, validation, and final generic Linalg lowering.

## Important APIs/data structures
The main pass class is `TosaToLinalg`, derived from generated `impl::TosaToLinalgBase`. Public APIs include `mlir::tosa::createTosaToLinalg`, `mlir::tosa::addTosaToLinalgPasses`, and `mlir::tosa::registerTosaToLinalgPipelines`. Pipeline options include a `validation` boolean.

## Control Flow
The pass marks Linalg, Tensor, and SCF legal, marks the TOSA dialect illegal, then re-legalizes TOSA ops not handled by this pass such as `ApplyScaleOp`, control-flow ops, constants, concat, slice, reshape, and pad. It applies full conversion with patterns from `populateTosaToLinalgConversionPatterns`. The pipeline builder optionally runs decompositions, canonicalization, shape inference, broadcastable preparation, named lowering, constant folding, optional target attachment/validation, and finally generic lowering.

## Dependencies
The file depends on Arith, Func, Index, Linalg, Math, SCF, Tensor, TOSA IR/target-env/transforms, pass options, and dialect conversion.

## Integration Points
This is the main user-facing entry for lowering TOSA to Linalg. It coordinates with `TosaToLinalgNamedPass.cpp`, TOSA validation/target attachment, and later passes that lower Tensor, SCF, Arith, or remaining TOSA operations.

## Risks
The pass intentionally does not legalize every TOSA op. Re-legalized operations must be handled elsewhere in the pipeline. Pipeline option defaults can affect whether target environment attributes are attached and whether validation runs.

## Test/build signals
Tests should cover standalone pass behavior, full pipeline registration, validation on/off, attach-target behavior, decomposition toggles, and failure when a non-exempt TOSA operation remains after conversion.
