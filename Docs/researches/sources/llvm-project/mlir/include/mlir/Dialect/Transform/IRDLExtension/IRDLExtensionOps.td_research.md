# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IRDLExtension/IRDLExtensionOps.td

## Purpose
Declares the IRDL-based matching operation for the Transform dialect extension.

## Important APIs/data structures
Defines `transform.irdl.collect_matching` as `IRDLCollectMatchingOp`. It implements `TransformOpInterface`, `MemoryEffectsOpInterface`, has a `SymbolTable`, and has no terminator. It takes a root transform handle, owns one single-block region, and returns a matched transform handle.

## Control flow
The operation searches under `root` for payload operations matching IRDL definitions in its body without registering them as dialect ops. The verifier enforces region/IRDL structure.

## Dependencies
Includes Transform dialect definitions, Transform interfaces, side effects, and symbol interfaces.

## Integration points
Integrates IRDL descriptions into Transform dialect matching workflows and exposes matches as ordinary transform handles.

## Risks
Because matching is based on unregistered IRDL definitions, verifier and interpreter code must carefully validate symbol and region content. Incorrect effects could make matching look mutating or allow unsafe reordering.

## Test/build signals
TableGen generation, parser/printer tests, verifier tests for malformed regions, and interpreter tests against simple IRDL definitions are the key signals.
