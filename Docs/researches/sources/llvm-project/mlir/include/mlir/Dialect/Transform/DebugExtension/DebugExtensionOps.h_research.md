# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/DebugExtension/DebugExtensionOps.h

## Purpose
Provides the generated C++ operation class declarations for Transform dialect debug extension operations.

## Important APIs/Data Structures
The file includes bytecode, transform dialect, match/transform interfaces, op definition/implementation, and side-effect interfaces, then expands `GET_OP_CLASSES` through `DebugExtensionOps.h.inc`.

## Control Flow
There is no manual control flow. Consumers include this header to access generated op classes. Operation behavior is supplied by generated declarations and corresponding implementation files.

## Dependencies
Depends on generated `mlir/Dialect/Transform/DebugExtension/DebugExtensionOps.h.inc`, produced from `DebugExtensionOps.td`. It also depends on Transform dialect infrastructure and interfaces required by the debug ops.

## Integration Points
The generated classes are registered by the debug extension and used by transform scripts, parsers, verifiers, bytecode handling, and transform application logic.

## Risks
Include drift between the `.td` traits/interfaces and this header can produce generated class compile failures. Missing the generated include target in build dependencies manifests as missing `.inc` errors.

## Test/Build Signals
Signals include successful generation and compilation of the debug ops include, plus parser/verifier tests for the debug extension operations.
