# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/Transforms/WideIntEmulationConverter.h

## Purpose
This header declares a `TypeConverter` for emulating wide integer types by splitting them into supported narrower halves.

## Important APIs/Data Structures
`mlir::arith::WideIntEmulationConverter` derives from `TypeConverter`. Its constructor takes the widest integer bitwidth supported by the target, and `getMaxTargetIntBitWidth()` exposes the chosen maximum.

## Control Flow
Conversion setup constructs the converter, which configures type mappings in its implementation. Pattern population functions then use the converter to rewrite operations from wide integer values into vectorized half-width representations.

## Dependencies
The header includes `mlir/Transforms/DialectConversion.h`. It is paired with `populateArithWideIntEmulationPatterns` in `Passes.h`.

## Integration Points
The converter integrates Arith with dialect conversion pipelines for targets that lack native wide integer operations. The documented representation is `i2N` to `vector<2xiN>`, where the first element is the low half and the second element is the high half.

## Risks
The converter currently supports power-of-two integer types that are exactly twice the target maximum. Incorrect assumptions about lane order or bitwidth can cause semantic errors in arithmetic and memory conversion.

## Test/Build Signals
Tests should cover type conversion for wide integer scalars and shaped types, lane ordering, and interaction with wide-int emulation patterns. Build success requires `TypeConverter` visibility.
