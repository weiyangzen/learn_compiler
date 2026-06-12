# Research: sources/llvm-project/mlir/lib/Dialect/UB/IR/CMakeLists.txt

## Purpose
Defines the `MLIRUBDialect` library target that implements UB dialect operations, attributes, and interfaces.

## Important APIs/data structures
The target compiles `UBOps.cpp`, exposes UB headers, and depends on generated ODS/interface outputs `MLIRUBOpsIncGen` and `MLIRUBOpsInterfacesIncGen`.

## Control Flow
CMake registers a dialect library, wires generated files as dependencies, and publicly links `MLIRIR`.

## Dependencies
Directly links core MLIR IR support. Conversion and interface headers are included by the implementation, while generated files supply operation, attribute, dialect, and interface classes.

## Integration Points
Provides the UB dialect implementation target consumed by dialects and conversions needing `ub.poison` or UB attributes.

## Risks
Missing generated dependencies could cause include-order races. Additional implementation dependencies may need explicit linkage if future UB ops grow beyond core IR use.

## Test/build signals
Successful build of `MLIRUBDialect` and any dialect linking it, such as Vector, validates this file. Parser/folder tests for UB ops validate functional integration.
