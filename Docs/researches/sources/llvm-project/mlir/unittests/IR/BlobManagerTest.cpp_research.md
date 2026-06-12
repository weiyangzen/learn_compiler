# Research: sources/llvm-project/mlir/unittests/IR/BlobManagerTest.cpp

## Purpose
This file tests dialect resource blob lookup and blob-map access for dense resource elements parsed from MLIR assembly resources.

## Important APIs/Data Structures
The tests use `DenseResourceElementsAttr`, `DenseResourceElementsHandle::getManagerInterface`, and `DialectResourceBlobManager`. The input module string includes a `dense_resource<blob1>` attribute and a `dialect_resources` section.

## Control Flow
Each test loads the test dialect, parses the module string, then queries the dense resource manager. One test directly looks up `blob1`; the other retrieves the resource attribute from the operation, accesses the blob map via callback, clears operations using the resource, and confirms the blob remains present.

## Dependencies
Dependencies include test dialect, dialect resource blob manager, parser support, and gtest.

## Integration Points
This validates parser-created resource blobs and the lifetime of resource storage independent of operations that reference them.

## Risks
The test depends on the exact resource syntax and blob name. It does not inspect blob contents beyond presence.

## Test/Build Signals
Passing tests signal that parsed dense resources register with the manager, are findable by name, and remain accessible after resource-using operations are removed.
