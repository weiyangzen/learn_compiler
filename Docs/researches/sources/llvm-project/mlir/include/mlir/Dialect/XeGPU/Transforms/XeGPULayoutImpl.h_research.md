# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Transforms/XeGPULayoutImpl.h

## Purpose

`XeGPULayoutImpl.h` declares XeGPU layout propagation, conflict resolution, cleanup, inference, and anchor layout setup utilities used by distribution and layout passes.

## Important APIs and Data Structures

Important APIs include `propagateLayouts`, `resolveLayoutConflicts`, `recoverTemporaryLayouts`, layout attribute removal/drop helpers, source-layout inference for broadcast/reduction/transpose/bitcast/interleave/deinterleave/shape-cast/insert/extract/scatter IO, result-layout setup for reductions/bitcasts/interleave/slices, anchor layout setup for gather, load matrix, scatter, store matrix, DPAS, DPAS MX, and `getConsumerLayoutAt`. Key data structures are `DistributeLayoutAttr`, `LayoutKind`, `SliceAttr`, `VectorType`, `TensorDescType`, and `uArch`.

## Control Flow

Layout propagation starts from anchor operations and pushes expected layouts through producers and consumers. Special inference functions invert or adapt layout metadata across vector operations. Setup functions choose legal layouts based on operation kind, consumer preferences, subgroup counts, element bit widths, chunk sizes, and target micro-architecture.

## Dependencies

It depends on XeGPU IR, XeGPU utils, Intel Xe2 uArch metadata, MLIR builtin types, op definitions, builders, value ranges, type converters, and operation operands/results.

## Integration Points

This header is a central integration point between XeGPU passes, op interfaces, layout attributes, vector transformations, and hardware-specific constraints in `uArch`.

## Risks

Incorrect inference can introduce layout conflicts or invalid redistributions that only appear in later lowering. Temporary layout attributes must be cleaned up consistently. Hardware-specific setup functions must stay synchronized with uArch instruction capability tables.

## Test/Build Signals

Signals include compilation of layout pass implementations, layout propagation tests for each special vector op, conflict-resolution tests, temporary attribute recovery/removal checks, and end-to-end distribution tests for load/store, DPAS, DPAS MX, reductions, and layout conversion.
