# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/PDLExtension/PDLExtensionOps.h

## Purpose
Provides generated op class declarations and PDL match hook storage for the Transform dialect PDL extension.

## Important APIs/data structures
Includes generated `PDLExtensionOps.h.inc` and declares `PDLMatchHooks`, a `TransformDialectData` subclass that owns a `PDLPatternModule`. It exposes `mergeInPDLMatchHooks` for named `PDLConstraintFunction`s and `getPDLConstraintHooks` for lookup.

## Control flow
Generated op code handles operation behavior. `PDLMatchHooks` merges external constraint functions into dialect-owned storage, then exposes the resulting hook map for PDL matching operations.

## Dependencies
Depends on bytecode, Transform dialect/interfaces, symbol table support, side effects, and PDL constraint/pattern module types.

## Integration points
`transform.pdl_match` uses PDL patterns and may consult hooks stored on the Transform dialect. Extension implementations and clients can populate hooks before interpretation.

## Risks
Constraint hook names must be unique or merge semantics must be well understood. Since hooks are stored as dialect data, context lifetime and registration order matter.

## Test/build signals
Build signals include generated op headers and explicit `TypeID` declaration for `PDLMatchHooks`. Runtime tests should cover hook registration, pattern lookup, and matching with custom constraints.
