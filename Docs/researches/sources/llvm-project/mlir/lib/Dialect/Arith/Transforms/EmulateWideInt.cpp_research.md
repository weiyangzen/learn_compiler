# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Transforms/EmulateWideInt.cpp

## Purpose
This file implements wide integer emulation by converting integers wider than the target supports into two-lane vectors of narrower integers. It also rewrites Arith, Func, and selected Vector operations to operate on the emulated representation.

## Important APIs/data structures
`arith::WideIntEmulationConverter` maps `i2N` to `vector<2xiN>` and `vector<...xi2N>` to `vector<...x2xiN>`. Conversion patterns cover constants, add/sub/mul, bitwise ops, comparisons, max/min, shifts, sign/zero extension, truncation, index casts, int/float casts, select, and `vector.print`.

## Control Flow
The pass validates `widestIntSupported`, constructs the converter and conversion target, marks Func, Arith, and `vector.print` dynamically legal, adds Vector as legal, populates Arith wide-int patterns plus Func signature/call/return conversions, and applies partial conversion. Helper routines split constants into low/high halves, extract or insert slices in the last vector dimension, and build result vectors. Arithmetic patterns compute low and high halves explicitly, propagating carry/borrow where required. Shift and cast patterns handle undefined narrow shifts with guards and delegate created wide operations back through the conversion pipeline.

## Dependencies
Dependencies include Arith IR/utils, `WideIntEmulationConverter`, Func IR/transforms, Vector IR, dialect conversion, APInt/APFloat, format utilities, and math extras.

## Integration Points
`populateArithWideIntEmulationPatterns` is the reusable entry point for clients. The pass integrates with function boundary conversion so wide integers can appear in function signatures and calls.

## Risks
Only widths exactly twice the supported max are converted; larger widths fail conversion. Several float/int conversions document precision or undefined-behavior limitations. The file contains duplicated local declarations in a few functions, which is a maintenance signal even if accepted by the current source snapshot.

## Test/build signals
Built in `MLIRArithTransforms`. Tests should cover scalar and vector wide integers, carry/borrow, signed and unsigned compares, shifts around the half-width boundary, function signature conversion, and int/float cast edge cases.
