# Research: sources/llvm-project/mlir/test/python/ir/auto_location_stable_abi.py

## Purpose
This small regression test documents the behavior of automatic locations when Python is built with the stable ABI, where frame introspection support is intentionally limited.

## Important APIs/Data Structures
The file uses `Context`, `Location.current`, `Location.unknown`, and module parsing/printing from `mlir.ir`. The key observable data is the operation location printed from `Location.current()`.

## Control Flow
A `run` decorator creates a fresh context and prints a test label. The only test enters an unknown-location context, queries the current location, and verifies that the automatic-location result remains unknown under stable ABI constraints.

## Dependencies
Dependencies are `gc` and `mlir.ir`. The semantics depend on the Python stable ABI build mode and the MLIR binding's fallback when traceback frames are unavailable.

## Integration Points
This file integrates with the same location context manager machinery as `auto_location.py`, but narrows the contract for stable ABI builds.

## Risks
The test is intentionally ABI-sensitive. If stable ABI frame support changes, expected behavior may need revision. It also relies on exact printed spelling of unknown locations.

## Test/Build Signals
The lit command is `%PYTHON %s | FileCheck %s`. The `CHECK-LABEL: TEST: testAutoLocationIsUnknown` section confirms the stable-ABI fallback.
