# Research: sources/llvm-project/offload/include/Shared/Requirements.h

## Purpose
This header models OpenMP `requires` directive flags and enforces consistency across registered translation units.

## Important APIs and Data Structures
It defines `OpenMPOffloadingRequiresDirFlags` values for no requirements, reverse offload, unified address, unified shared memory, dynamic allocators, and the `ompx` auto zero-copy extension. `RequirementCollection` stores `SetFlags` and exposes `addRequirements` and `getRequirements`.

## Control Flow
The first non-undefined requirements value initializes the collection. Later additions are checked for consistency clause-by-clause. A special transition from `OMP_REQ_NONE` to `OMPX_REQ_AUTO_ZERO_COPY` is allowed for device-initialization-time zero-copy decisions.

## Dependencies
It depends on `Shared/Debug.h`, LLVM `StringRef`, assertions, and fixed-width integers.

## Integration Points
`PluginManager` owns a `RequirementCollection` and exposes requirement access to device/plugin initialization and runtime behavior such as unified shared memory and auto zero-copy.

## Risks
Inconsistent requirements call `FATAL_MESSAGE`, aborting the process. The minimal consistency check only compares selected clauses and assumes first registration is authoritative.

## Test and Build Signals
Tests should register multiple translation units with matching and mismatched `requires` clauses and verify unified shared memory/auto-zero-copy behavior.
