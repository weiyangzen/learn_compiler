# Research: sources/llvm-project/mlir/include/mlir/TableGen/Dialect.h

## Purpose
This header declares the TableGen wrapper for MLIR dialect definitions.

## Important APIs/Data Structures
`Dialect` wraps an LLVM TableGen record and exposes dialect name, C++ namespace, C++ class name, summary, description, dependent dialects, extra class declaration, canonicalizer/materializer/destructor flags, attribute and region verifier flags, fallback operation interface flag, default attr/type parser-printer flags, extensibility, discardable attributes, and comparisons.

## Control Flow
Dialect generators construct `Dialect` from a record, query its metadata, and emit dialect class declarations, definitions, registration hooks, parser/printer dispatch, verifier hooks, and documentation.

## Dependencies
It depends on `LLVM.h`, LLVM TableGen `Record`, strings, and vectors.

## Integration Points
It is used by dialect, op, attr/type, namespace, and documentation generation. `DialectNamespaceEmitter` consumes the C++ namespace from this wrapper.

## Risks
Dependent dialect names are cached as `StringRef` values tied to record storage. Flags in TableGen must match generated method declarations to avoid link errors. Extensible dialect behavior changes runtime registration assumptions.

## Test/Build Signals
Tests should generate dialects with dependencies, custom destructor, verifiers, canonicalizer/materializer hooks, fallback interfaces, default parser/printer dispatch, discardable attributes, and extensibility enabled.
