# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/TuneExtension/TuneExtension.h

## Purpose
Declares the public registration hook for the Transform dialect tune extension.

## Important APIs/data structures
Exposes `mlir::transform::registerTuneExtension(DialectRegistry &dialectRegistry)`.

## Control flow
No implementation is present. Tools call this function during registry construction.

## Dependencies
Only forward declares `DialectRegistry`.

## Integration points
Required for Transform IR that contains tuning knobs or alternative schedule choices.

## Risks
Without registration, tune extension ops fail to parse and cannot be interpreted.

## Test/build signals
Compilation plus parse/interpreter tests for `transform.tune.*` operations verify the hook.
