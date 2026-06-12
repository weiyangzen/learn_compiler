# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Transform/Interpreter.h

## Purpose
This header provides the C interface to the Transform dialect interpreter and its options object.

## Important APIs/Data Structures
- `MlirTransformOptions` is an opaque options handle.
- Creation/destruction APIs manage options lifetime.
- Option toggles control expensive checks and enforcement of a single top-level transform op.
- `mlirTransformApplyNamedSequence` applies a transform script to a payload operation.
- `mlirMergeSymbolsIntoFromClone` merges symbols from a cloned operation into a target.

## Control Flow
Clients create options, configure them, invoke `mlirTransformApplyNamedSequence` with payload, transform root, transform module, and options, then destroy the options. Symbol merging clones `other`, merges into `target`, and reports failure on incompatible public symbol conflicts.

## Dependencies
The header directly includes `mlir-c/IR.h` and `mlir-c/Support.h`.

## Integration Points
It integrates C clients with Transform dialect named-sequence execution, ModuleOp-based transform libraries, and symbol merging utilities used by transform script composition.

## Risks
`transformRoot` must implement `TransformOpInterface`, and `transformModule` must be a module operation. Option handles are caller-owned. Symbol merge behavior can rename private symbols but rejects conflicting public symbols.

## Test/Build Signals
Tests should cover option round-tripping, successful named-sequence application, failure paths for invalid roots/modules, and symbol merge conflicts.
