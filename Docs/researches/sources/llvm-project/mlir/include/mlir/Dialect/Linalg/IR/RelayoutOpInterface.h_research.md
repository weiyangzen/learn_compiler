# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/RelayoutOpInterface.h

## Purpose
This header exposes the generated C++ declarations for the Linalg relayout operation interface. It is the C++ include point for ops that implement the TableGen-defined `RelayoutOpInterface`.

## Important APIs/Data Structures
The header includes `mlir/IR/OpDefinition.h` and the generated `mlir/Dialect/Linalg/IR/RelayoutOpInterface.h.inc`. The API surface itself comes from the generated include, which is produced from `RelayoutOpInterface.td`.

## Control Flow
Consumers include this header to make the generated interface type and method declarations visible. There is no local control flow; the header is a thin wrapper around generated code.

## Dependencies
It depends on MLIR op definition infrastructure and on a generated include emitted by the Linalg IR TableGen build. The interface semantics are declared in the paired `.td` file.

## Integration Points
The interface is intended for Linalg relayout operations, currently `linalg.pack` and `linalg.unpack`. Transform, tiling, bufferization, or layout-propagation code can include this header to identify relayout ops through a shared interface rather than concrete op classes.

## Risks
The header is small, so the main risk is generated-include drift: changes in the `.td` contract must be reflected by TableGen outputs and all consumers. If include paths or guard names diverge from the generated target, downstream compilation fails quickly.

## Test/Build Signals
Compilation of files including `RelayoutOpInterface.h` verifies the generated include is present and consistent. Interface behavior should be exercised by tests for `linalg.pack`, `linalg.unpack`, and transforms that operate on relayout ops.
