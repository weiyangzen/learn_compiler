# Research: sources/llvm-project/mlir/test/lib/Transforms/TestSingleFold.cpp

## Purpose
Provides a test pass that folds each operation at most once and removes dead constants produced during folding.

## Important APIs/Data Structures
`TestSingleFold` combines `PassWrapper` with `RewriterBase::Listener`, uses `OperationFolder::tryToFold`, and tracks inserted/erased constants in `existingConstants`.
Local definitions observed: `TestSingleFold`.

## Control Flow
The pass collects operations in preorder, folds them in reverse with a bounded `max-iterations` option, records constants inserted by the folder listener, and erases tracked constants with no uses at the end.

## Dependencies
Depends on MLIR pass infrastructure and fold utilities.
Includes/imports observed: `mlir/Pass/Pass.h`; `mlir/Transforms/FoldUtils.h`.

## Integration Points
Registered as `test-single-fold` for tests that need deterministic single-pass folding instead of canonicalizer fixed-point behavior.

## Risks
Only operations seen in the initial walk are folded; newly inserted nonconstant operations are not revisited.

## Test/Build Signals
Tests can vary `max-iterations` and inspect one-shot folding plus cleanup of unused constants.

Source length: 93 lines.
