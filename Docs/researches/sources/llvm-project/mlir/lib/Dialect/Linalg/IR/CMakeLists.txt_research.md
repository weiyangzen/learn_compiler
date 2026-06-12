# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/IR/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRLinalgDialect` library target, which contains the core Linalg dialect, operation implementations, interfaces, relayout ops, and value-bounds interface integration.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRLinalgDialect ...)` creates the dialect library.
- Sources include `LinalgInterfaces.cpp`, `LinalgOps.cpp`, `LinalgDialect.cpp`, and `ValueBoundsOpInterfaceImpl.cpp`.
- Generated dependencies include Linalg interface, op, enum, structured-op, relayout-op, and sharding-interface `.inc` targets.
- Public link libraries cover affine, arith, bufferization, destination-style interfaces, indexing-map interfaces, parser, sparse tensor, SCF, math, memref, tensor, value bounds, view-like interfaces, and core IR.

## Control Flow

CMake configures one dialect library target from the listed source files, wires TableGen-generated dependencies, and exposes public link dependencies to downstream users. Runtime behavior is in the compiled source files, not this build script.

## Dependencies

The target depends on generated Linalg op/interface code and a broad set of MLIR dialects and interfaces needed by Linalg operations, verification, parsing, folding, bufferization, shape reasoning, and transforms.

## Integration Points

`MLIRLinalgDialect` is the core library consumed by MLIR tools, transformations, conversion passes, and dialect registries that need Linalg IR support. Its public dependencies allow users to interact with destination-style operations, shaped operands, affine maps, and tensor/memref semantics.

## Risks

Missing generated dependencies can create flaky parallel builds where `.inc` files are used before generation. Missing link libraries surface as unresolved symbols in tools that use Linalg verification or interfaces. Adding new op implementations or interface integrations requires keeping the source and dependency lists synchronized.

## Test/build signals

Build signals include successful generation of all Linalg `.inc` targets and compilation/linkage of `MLIRLinalgDialect`. Test signals include dialect registration, parsing/printing/verifying Linalg ops, interface availability, and successful linkage of tools that depend on Linalg IR.
