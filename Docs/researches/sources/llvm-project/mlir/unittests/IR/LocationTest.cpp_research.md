# Research: sources/llvm-project/mlir/unittests/IR/LocationTest.cpp

## Purpose
This file tests walking MLIR location attributes while avoiding traversal into non-location metadata attributes.

## Important APIs/Data Structures
The key structures are `FileLineColLoc`, `FusedLoc`, `LocationAttr`, `ArrayAttr`, `BoolAttr`, and location `walk`.

## Control Flow
Tests create fused locations with either a boolean metadata attribute or an array metadata attribute containing other locations. They walk the fused location and collect visited `LocationAttr` values, expecting only the fused location and its direct location children.

## Dependencies
Dependencies include location IR, builders, and gtest.

## Integration Points
The file validates location traversal behavior used by diagnostics, location transforms, and metadata-aware IR walkers.

## Risks
The tests intentionally ensure location-like attributes nested under non-location metadata are skipped. A generic attribute walker would fail this contract.

## Test/Build Signals
Passing tests signal that location walking visits actual location structure and does not recurse into arbitrary non-location metadata attributes.
