# Research: sources/llvm-project/mlir/examples/transform/Ch2/include/CMakeLists.txt

## Purpose
This file defines TableGen generation for the Chapter 2 transform extension operation declarations, definitions, and documentation.

## Important APIs/Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `MyExtension.td`, runs `mlir_tablegen` for `MyExtension.h.inc` with `-gen-op-decls` and `MyExtension.cpp.inc` with `-gen-op-defs`, creates `MyExtensionCh2IncGen`, and adds generated operation documentation as `MyExtensionCh2.md` under `Tutorials/transform`.

## Control Flow
CMake consumes `MyExtension.td`, schedules header and implementation include generation, then exposes a public TableGen target that the library CMake file can depend on.

## Dependencies
The file depends on MLIR TableGen CMake functions and the local ODS file `MyExtension.td`.

## Integration Points
It integrates with `Ch2/include/MyExtension.h`, which includes `MyExtension.h.inc`, and `Ch2/lib/MyExtension.cpp`, which includes `MyExtension.cpp.inc`.

## Risks
If the ODS file changes without regenerating the include target, the C++ declarations and definitions can become stale. The generated documentation target is also tied to the same ODS symbol names.

## Test/Build Signals
Build signals are successful generation of both `.inc` files and successful availability of `MyExtensionCh2IncGen` before compiling `MyExtensionCh2`.
