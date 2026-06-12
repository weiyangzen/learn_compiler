# Research: sources/llvm-project/mlir/lib/Dialect/MPI/IR/CMakeLists.txt

## Purpose
This file defines the `MLIRMPIDialect` library that compiles MPI dialect and operation implementations.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with `MPIOps.cpp` and `MPI.cpp`. It declares generated dependencies `MLIRMPIIncGen`, `MLIRMPIOpsIncGen`, `MLIRMPITypesIncGen`, and `MLIRMPIAttrsIncGen`.

## Control Flow
CMake creates a dialect library target and wires generated TableGen output before C++ compilation. The two source files provide dialect/type/attribute registration and operation hooks.

## Dependencies
The target links publicly against `MLIRDialect`, `MLIRDLTIDialect`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRInferTypeOpInterface`, and `MLIRSideEffectInterfaces`. These match MPI operation canonicalization, DLTI constant folding, memref buffers, and generated op interfaces.

## Integration Points
Consumers link `MLIRMPIDialect` to parse, print, verify, canonicalize, and lower MPI dialect operations. Public linkage exposes required IR and interface dependencies to downstream dialect users.

## Risks
Missing generated dependencies can break parallel builds. Missing `MLIRDLTIDialect` or `MLIRMemRefDialect` would affect canonicalization helpers in `MPIOps.cpp`. The build target must stay in sync with TableGen definitions for ops, attrs, and types.

## Test/build signals
Successful target build confirms generated include availability. MPI dialect parser, verifier, and canonicalization tests validate that the compiled library is complete.
