# Research: sources/llvm-project/mlir/include/mlir/Interfaces/DestinationStyleOpInterface.h

## Purpose
This header declares C++ support for `DestinationStyleOpInterface`, mainly the verifier entry point used by generated interface code. It provides the includes needed for operations that model destination-passing style.

## Important APIs/Data Structures
The custom declaration is `mlir::detail::verifyDestinationStyleOpInterface(Operation *op)`. The header includes MLIR builders, builtin types, IR mapping, op definitions, values, and `SmallVector`, then includes the generated `DestinationStyleOpInterface.h.inc`.

## Control Flow
Concrete DPS operations include the generated interface declarations. During op verification, the generated interface verifier calls `detail::verifyDestinationStyleOpInterface`, which enforces the invariants described in the TableGen file.

## Dependencies
Dependencies are MLIR IR core headers and the generated interface include. The verifier implementation is expected to live in the corresponding MLIR library source, not in this header.

## Integration Points
Tiling, bufferization, tensor-slice transformations, and structured-op utilities include this header to identify DPS inputs, init operands, tied results, and tensor/buffer semantics.

## Risks
The header exposes verification but not its implementation; missing linkage to the implementation library will produce link failures. Consumers must also include the right generated header path from the build tree. Incorrect op implementations of `getDpsInitsMutable` can still compile but fail verifier or transformation assumptions.

## Test/Build Signals
Compilation should confirm generated interface inclusion and verifier symbol availability. Runtime verifier tests should cover tensor init/result tie checks, memref-only no-result cases, and invalid non-consecutive init operand ranges.
