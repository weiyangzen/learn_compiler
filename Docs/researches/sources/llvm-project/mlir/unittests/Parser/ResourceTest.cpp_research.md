# Research: sources/llvm-project/mlir/unittests/Parser/ResourceTest.cpp

## Purpose
`ResourceTest.cpp` verifies parser resource-key conflict handling for bytecode/assembly resources associated with the MLIR test dialect.

## Important APIs and Data Structures
`parseSourceString`, test dialect resource attributes, resource key registration, diagnostic matching through GoogleMock, and MLIR test dialect registration.

## Control Flow
The test sets up the test dialect, parses IR containing resource references with colliding keys, and expects parser diagnostics that identify the conflict instead of silently accepting ambiguous resource data.

## Dependencies
Depends on MLIR parser, test dialect/test attributes, and GoogleMock.

## Integration Points
Resource parsing supports external data embedded or referenced by MLIR assembly/bytecode. Conflict detection protects dialects that rely on unique resource keys.

## Risks
If conflicts are not detected, resource-backed attributes can bind to the wrong payload. If diagnostics are too strict or too loose, valid resource files may fail or invalid files may be accepted.

## Test and Build Signals
`MLIRParser.ResourceKeyConflict` passing is the direct test signal.
