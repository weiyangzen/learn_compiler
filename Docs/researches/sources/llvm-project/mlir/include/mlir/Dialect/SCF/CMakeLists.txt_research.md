# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/CMakeLists.txt

## Purpose
Top-level CMake aggregation for the SCF dialect include tree.

## Important APIs/Data Structures
This build file wires SCF IR, transform ops, transforms, and utilities into the configured MLIR build through subdirectories.

## Control Flow
CMake evaluates it during configuration and descends into child directories. There is no runtime control flow.

## Dependencies
Depends on the SCF include subdirectory layout and each child `CMakeLists.txt` file in this work item.

## Integration Points
Makes SCF generated dialect, pass, transform-op, and interface headers available to downstream MLIR targets.

## Risks
Omitting a subdirectory can remove generated include targets; adding new generated outputs without appropriate dependencies can cause parallel build races.

## Test/Build Signals
A successful configure/generate step and availability of SCF generated headers are the main signals. Missing include errors in SCF consumers indicate integration drift.
