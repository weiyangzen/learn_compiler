# Research: sources/llvm-project/orc-rt/unittests/NativeDylibManagerSPSCITest.cpp

## Purpose
Tests SPS wrapper access to `NativeDylibManager` operations through direct wrapper calls.

## Important APIs and Data Structures
Uses `NativeDylibManagerSPSCI`, `NativeDylibManager`, `SPSWrapperFunction`, `Session`, `CommonTestUtils`, `DirectCaller`, and a test fixture managing a session and manager instance.

## Control Flow
The fixture registers wrapper symbols, loads the shared test library, unloads handles, and performs symbol lookups through serialized wrapper calls, checking both success and error cases.

## Dependencies
Depends on the native dylib manager, SPS wrappers, session scaffolding, test shared library, and GoogleTest.

## Integration Points
Validates that remote-call serialization matches direct manager behavior for dynamic library operations.

## Risks
Risks include object-address mismatches, wrapper signature drift, fixture library path issues, and errors being serialized differently than direct APIs.

## Test and Build Signals
Signals are passing registration, load/unload, nonexistent library, bad handle, and single/multiple lookup tests.
