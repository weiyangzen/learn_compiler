# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/TuneExtension/TuneExtensionOps.h

## Purpose
Exposes generated C++ op classes for Transform dialect tune extension operations.

## Important APIs/data structures
Includes `TransformOps.h`, `TransformInterfaces.h`, builtin attributes, op definitions, and generated `TuneExtensionOps.h.inc`.

## Control flow
There is no local control flow. Generated classes provide parser/printer/verifier and operation wrappers.

## Dependencies
Depends on core Transform ops because tune alternatives use `transform.yield` and interact with transform control-flow/result values.

## Integration points
Used by the tune extension implementation and clients manipulating `transform.tune.knob` and `transform.tune.alternatives`.

## Risks
Namespace and generated include ordering must match the TableGen declarations. Tuning ops rely on transform parameter interfaces being available.

## Test/build signals
Compilation and parser/printer tests for tune ops are the main signals.
