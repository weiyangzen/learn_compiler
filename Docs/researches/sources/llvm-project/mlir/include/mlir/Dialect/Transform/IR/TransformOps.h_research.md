# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformOps.h

## Purpose
Declares generated C++ operation classes for the core Transform dialect and provides builder callback type aliases for sequence-like operations.

## Important APIs/Data Structures
The header includes bytecode, Transform attributes, dialect, types, match/transform interfaces, op support, pattern match, symbol table, call/cast/control-flow/function/loop interfaces, and generated op declarations through `GET_OP_CLASSES` and `TransformOps.h.inc`.

It forward-declares `FailurePropagationMode` and `FailurePropagationModeAttr`. It defines `SequenceBodyBuilderFn` and `SequenceBodyBuilderArgsFn`, callback aliases used to populate `SequenceOp` bodies with a builder, location, root handle, and optional additional values.

## Control Flow
The header does not implement operation behavior. Generated op classes and implementation files provide parsing, verification, building, interfaces, and transform application. Builder callbacks are invoked by sequence builders to construct region bodies.

## Dependencies
Depends on generated Transform op declarations from `TransformOps.td`, generated attributes/types, Transform interfaces, and several MLIR operation interfaces needed by the generated ops.

## Integration Points
Used by transform interpreter code, transform dialect clients, extensions, tests, and passes that construct or analyze Transform IR. The sequence builder callback types are public conveniences for constructing common Transform IR control structures.

## Risks
This is a central include and can cause broad rebuilds when changed. Include omissions can break generated op declarations because TableGen-emitted classes reference many interfaces. Changing callback aliases or generated include setup can break clients constructing sequences.

## Test/Build Signals
Signals include successful generation and compilation of `TransformOps.h.inc`, parser/verifier tests for core Transform ops, and C++ builder tests that use sequence body callbacks.
