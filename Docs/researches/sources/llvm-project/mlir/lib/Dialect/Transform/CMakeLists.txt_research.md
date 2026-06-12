# Research: sources/llvm-project/mlir/lib/Dialect/Transform/CMakeLists.txt

## Purpose
Defines the top-level CMake inclusion list for MLIR Transform dialect subdirectories. It wires the core IR, interfaces, transforms, utilities, and extension libraries into the build.

## Important APIs/data structures
- Uses CMake `add_subdirectory` entries.
- Subdirectories include `DebugExtension`, `Interfaces`, `IR`, `IRDLExtension`, `LoopExtension`, `PDLExtension`, `SMTExtension`, `Transforms`, `TuneExtension`, and `Utils`.

## Control Flow
CMake processes this file in order and descends into each listed subdirectory. Each child directory contributes its own targets, generated sources, and dependencies.

## Dependencies
Depends on the existence of the listed subdirectories and their CMake definitions. It does not define libraries directly; it delegates all target creation.

## Integration Points
This is the build entry point for the Transform dialect subtree under `lib/Dialect/Transform`. Removing or reordering entries can affect target discovery and dependency availability for downstream MLIR libraries.

## Risks
A missing subdirectory or target-generation dependency in a child CMake file would surface during configuration. Because this file only delegates, build failures often originate in child directories rather than here.

## Test/build signals
CMake configure should succeed and all Transform dialect subtargets should appear in the generated build graph. Build tests should verify debug, IR, interface, extension, transform, and utility targets are reachable.
