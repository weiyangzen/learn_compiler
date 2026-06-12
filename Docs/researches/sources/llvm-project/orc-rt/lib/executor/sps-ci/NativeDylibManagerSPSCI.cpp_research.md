# Research: sources/llvm-project/orc-rt/lib/executor/sps-ci/NativeDylibManagerSPSCI.cpp

## Purpose
Implements SPS wrapper symbols for remote access to `NativeDylibManager` service operations.

## Important APIs and Data Structures
Important wrapper functions are load, unload, and lookup adapters plus `addNativeDylibManager`. They use `WrapperFunction::handleWithAsyncMethod` against `NativeDylibManager` methods.

## Control Flow
Each wrapper deserializes an object address plus operation arguments, calls the corresponding async manager method, and serializes the callback result. Registration installs the wrapper-function names and addresses into a `SimpleSymbolTable`.

## Dependencies
Depends on `NativeDylibManagerSPSCI.h`, `NativeDylibManager.h`, and `SPSWrapperFunction.h`.

## Integration Points
Integrated by bootstrap/service symbol tables and exercised by direct SPSCI unit tests that call into a real manager instance.

## Risks
Risks include wrong object-address serialization, SPS signature drift relative to manager method signatures, and failure/error payloads being serialized differently from direct manager calls.

## Test and Build Signals
Signals are NativeDylibManagerSPSCITest registration, load/unload, nonexistent library, bad handle, and lookup scenarios.
