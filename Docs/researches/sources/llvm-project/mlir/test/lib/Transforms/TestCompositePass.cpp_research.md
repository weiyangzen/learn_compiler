# Research: sources/llvm-project/mlir/test/lib/Transforms/TestCompositePass.cpp

## Purpose
Registers a composite fixed-point pass pipeline for testing pass-manager pipeline composition.

## Important APIs/Data Structures
Uses `registerPassPipeline`, `createCompositeFixedPointPass`, `createCanonicalizerPass`, and `createCSEPass`.

## Control Flow
The pipeline parser rejects nonempty options, then adds a composite fixed-point pass named `TestCompositePass` whose inner pipeline runs canonicalization followed by CSE.

## Dependencies
Depends on pass manager, pass registry, and transform pass factories.
Includes/imports observed: `mlir/Pass/Pass.h`; `mlir/Pass/PassManager.h`; `mlir/Pass/PassRegistry.h`; `mlir/Transforms/Passes.h`.

## Integration Points
Exposes the pipeline name `test-composite-fixed-point-pass` for `mlir-opt` pipeline tests.

## Risks
No custom options are accepted; accidental options make registration parsing fail.

## Test/Build Signals
Tests should invoke the pipeline name and observe repeated canonicalizer/CSE behavior to convergence.

Source length: 38 lines.
