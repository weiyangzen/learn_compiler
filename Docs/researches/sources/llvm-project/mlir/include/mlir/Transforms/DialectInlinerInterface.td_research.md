# Research: sources/llvm-project/mlir/include/mlir/Transforms/DialectInlinerInterface.td

## Purpose

`DialectInlinerInterface.td` defines the TableGen dialect interface declaration for dialect-specific inlining behavior.

## Important APIs and Data Structures

- The file is consumed with `-gen-dialect-interface-decls`.
- It defines declarations used to generate `DialectInlinerInterface.h.inc`.
- The generated interface lets dialects participate in legality checks, terminator handling, and region/value mapping for inlining.

## Control Flow

CMake selects this file as `LLVM_TARGET_DEFINITIONS`, then MLIR TableGen emits dialect interface declarations. Dialect C++ code includes the generated declarations and implements interface hooks. The inliner queries registered dialect interfaces when deciding whether and how to inline.

## Dependencies

It depends on MLIR TableGen dialect-interface infrastructure and the CMake generation target in `Transforms/CMakeLists.txt`.

## Integration Points

The generated interface is part of MLIR transform infrastructure and is used by inlining utilities/passes. Dialects register implementations to customize inlining legality and transformations.

## Risks

TableGen interface changes alter generated C++ APIs and can break dialect implementations. Since this file feeds generated headers, build target dependencies must ensure generation precedes compilation.

## Test and Build Signals

Signals include successful `MLIRTransformsDialectInterfaceIncGen`, dialect implementation builds, inliner pass tests for dialect-specific hooks, and generated header diffs when interface methods change.
