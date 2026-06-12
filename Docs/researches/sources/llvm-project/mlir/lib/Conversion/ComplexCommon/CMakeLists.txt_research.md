# Research: sources/llvm-project/mlir/lib/Conversion/ComplexCommon/CMakeLists.txt

## Purpose
Defines the shared `MLIRComplexDivisionConversion` library that contains reusable complex division lowering helpers.

## Important APIs/data structures
Uses `add_mlir_conversion_library` for `DivisionConverter.cpp`. The exported functionality is consumed by Complex-to-LLVM and Complex-to-Standard lowerings.

## Control Flow
CMake registers the source, links LLVM `Core`, and publishes the dialect libraries needed by both LLVM and standard arithmetic implementations.

## Dependencies
Links Arith, Complex, LLVM, and Math dialect libraries.

## Integration Points
This is a common utility target rather than a pass target. Conversion libraries depend on it to share algebraic and range-reduction complex division algorithms.

## Risks
Dependency drift can break either consumer: LLVM lowering needs LLVMDialect symbols, while standard lowering needs Arith/Math symbols. Because it is shared, algorithmic changes affect multiple conversion paths.

## Test/build signals
Build success validates shared symbol availability. Behavioral tests should compare Complex-to-LLVM and Complex-to-Standard division output for basic and improved range modes.
