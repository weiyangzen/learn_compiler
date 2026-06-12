# Research: sources/llvm-project/orc-rt/unittests/NativeDylibManagerTest.cpp

## Purpose
Tests direct `NativeDylibManager` service behavior.

## Important APIs and Data Structures
Uses `NativeDylibManager`, `Session`, helper functions `syncLoad`, `syncUnload`, `syncLookup`, and the shared `NativeDylibManagerTestLib` fixture.

## Control Flow
Tests create a manager, load and unload a library, reject nonexistent libraries and unrecognized handles, handle duplicate loads/refcounts, look up one or more exported symbols, and reject missing symbols or bad handles.

## Dependencies
Depends on native dylib manager headers, session/test utilities, optional values, and GoogleTest.

## Integration Points
Protects the platform dynamic-library service used by ORC executor processes and exposed via SPSCI wrappers.

## Risks
Risks include platform loader differences, refcount/order bugs, and symbol visibility/path assumptions.

## Test and Build Signals
Signals are passing `NativeDylibManagerTest.*` cases and successful loading of the test shared library.
