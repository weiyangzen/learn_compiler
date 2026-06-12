# Research: sources/llvm-project/orc-rt/lib/executor/sps-ci/AllSPSCI.cpp

## Purpose
Implements aggregate registration for all built-in SPS C-interface modules.

## Important APIs and Data Structures
The key API is `sps_ci::addAll(SimpleSymbolTable &ST)`, currently delegating to `addSimpleNativeMemoryMap`.

## Control Flow
`addAll` calls individual module registration helpers in sequence and returns the first error encountered.

## Dependencies
Depends on `AllSPSCI.h` and the specific module headers it aggregates, currently `SimpleNativeMemoryMapSPSCI.h`.

## Integration Points
Used by bootstrap default symbol construction to expose a standard set of SPSCI entries.

## Risks
Risks include forgetting to add new service modules to the aggregate function and duplicate symbol conflicts when composing modules.

## Test and Build Signals
Signals are BootstrapInfo tests that check default SPSCI symbols and registration tests for included modules.
