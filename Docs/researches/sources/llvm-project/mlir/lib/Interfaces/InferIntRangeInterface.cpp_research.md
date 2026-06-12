# Research: sources/llvm-project/mlir/lib/Interfaces/InferIntRangeInterface.cpp

## Purpose
This file implements core storage and adapters for integer range inference. It represents unsigned and signed bounds together and bridges old/new range inference callback forms.

## Important APIs/data structures
`ConstantIntRanges` stores `umin`, `umax`, `smin`, and `smax` as `APInt`s. APIs include `getStorageBitwidth`, `maxRange`, `constant`, `range`, `fromSigned`, `fromUnsigned`, `rangeUnion`, `intersection`, and `getConstantValue`. `IntegerValueRange` wraps possibly-uninitialized ranges. Helpers include `getIntValueRanges`, `defaultInferResultRanges`, and `defaultInferResultRangesFromOptional`.

## Control Flow
Signed and unsigned constructors derive the alternate interpretation conservatively when sign domains cross. Union/intersection combine each signed and unsigned component separately, with bitwidth 0 acting as non-integer poison. Adapter functions unpack initialized lattice values, convert constant attributes to storage-width APInts, and call interface inference callbacks.

## Dependencies
It depends on builtin types, type utilities, `APInt`, generated `InferIntRangeInterface.cpp.inc`, and optional support.

## Integration Points
Integer range analysis, shape reasoning, and dialect-level inference methods use this file as the common value representation. `InferIntRangeCommon.cpp` builds arithmetic transfer functions on top of it.

## Risks
Bitwidth 0 for non-integers must not be fed into normal APInt comparisons. Combining signed and unsigned facts independently can be conservative but must remain sound. Index values use a fixed internal storage width.

## Test/build signals
Signals include range-analysis unit tests for constants, signed/unsigned wrap cases, union/intersection behavior, and build of `MLIRInferIntRangeInterface`.
