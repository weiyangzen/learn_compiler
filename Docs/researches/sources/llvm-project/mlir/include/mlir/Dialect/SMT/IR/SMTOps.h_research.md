# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTOps.h

## Purpose
This header is the public C++ aggregation point for SMT dialect operation classes. It exposes generated operation declarations and the interfaces needed by those operation classes.

## Important APIs/Data Structures
The key API surface is the generated set of SMT operation classes included by defining `GET_OP_CLASSES` and including `mlir/Dialect/SMT/IR/SMT.h.inc`. This generated include contains C++ classes for core SMT ops, integer ops, bit-vector ops, and other SMT operations aggregated by the dialect's TableGen setup.

## Control Flow
The file has no runtime control flow. Its include sequence controls compilation: it first includes MLIR operation implementation and interface headers, then includes SMT attributes, dialect, and types, and finally expands the generated op classes.

## Dependencies
Direct dependencies include `OpImplementation`, `SymbolTable`, control-flow, infer-type, and side-effect interfaces. SMT-specific dependencies are `SMTAttributes.h`, `SMTDialect.h`, and `SMTTypes.h`. The generated `SMT.h.inc` must be available from TableGen.

## Integration Points
This header is consumed by C++ implementations, passes, visitors, lowerings, and translations that need concrete SMT op class names. `SMTVisitors.h` includes it to get the operation types used in `TypeSwitch` cases. Operation implementation files use this header to attach folders, verifiers, builders, canonicalizers, and parser/printer definitions declared in TableGen.

## Risks
Because this is a central aggregation header, extra dependencies here can cause broad rebuilds. Missing interface includes can break generated method declarations if TableGen emits interface base classes or method signatures that require them. Generated op names are source-level APIs for downstream C++ code, so TableGen renames have compatibility impact.

## Test/Build Signals
The primary signal is successful compilation of all SMT operation implementation and users. Generated header consistency is validated when `SMT.h.inc` is produced and consumed. A simple downstream include test that constructs or matches an SMT op would catch missing transitive dependencies.
