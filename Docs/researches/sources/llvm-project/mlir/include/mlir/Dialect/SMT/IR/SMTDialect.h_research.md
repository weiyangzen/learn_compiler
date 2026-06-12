# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTDialect.h

## Purpose
This header is the public C++ entry point for the SMT dialect definition. It gathers the minimal MLIR dialect dependencies and includes generated declarations for the dialect class and SMT enum definitions.

## Important APIs/Data Structures
The important API is the generated dialect class pulled in through `mlir/Dialect/SMT/IR/SMTDialect.h.inc`. The header also includes `SMTEnums.h.inc`, which exposes enum classes and helpers generated from SMT TableGen files such as bit-vector and integer comparison predicates. No hand-written class members are declared directly in this header.

## Control Flow
There is no executable control flow. The header participates in C++ compilation by making generated declarations visible to dialect users. Include guards prevent repeated inclusion.

## Dependencies
The file includes `mlir/IR/BuiltinOps.h`, `mlir/IR/Dialect.h`, and `mlir/Support/LLVM.h`, then includes generated SMT dialect and enum headers. Its correctness depends on TableGen targets having generated the `.inc` files before C++ compilation of users that include this header.

## Integration Points
`SMTOps.h`, `SMTTypes.h`, SMT attributes, and dialect registration code depend on this header to refer to `mlir::smt::SMTDialect`. The dialect TableGen definition in `SMTDialect.td` is the source for the generated dialect include consumed here. Downstream passes and translations include this header when they need dialect registration or enum declarations.

## Risks
Because this header is small and generated-code oriented, the main risk is build ordering: missing or stale generated `.inc` files will break compilation. Adding heavy dependencies here would increase rebuild scope for all SMT users. Generated enum exposure also means enum changes in TableGen can become source compatibility changes for C++ clients.

## Test/Build Signals
Successful compilation of any SMT dialect user is the primary signal. The relevant generated artifacts are `SMTDialect.h.inc` and `SMTEnums.h.inc`. Include-what-you-use style failures would show up if downstream code relies on transitive includes removed from this header.
