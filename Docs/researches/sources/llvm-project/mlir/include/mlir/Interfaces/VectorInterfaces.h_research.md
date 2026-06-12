# Research: sources/llvm-project/mlir/include/mlir/Interfaces/VectorInterfaces.h

## Purpose
This header is the C++ include point for generated vector operation interfaces. It gathers the minimal IR and pattern dependencies required by `VectorInterfaces.td` and then includes the generated interface declarations.

## Important APIs/Data Structures
- The header itself declares no hand-written classes.
- It includes `AffineMap`, builtin types, op definition support, and pattern rewrite support.
- The generated `mlir/Interfaces/VectorInterfaces.h.inc` supplies `VectorUnrollOpInterface` and `VectorTransferOpInterface`.

## Control Flow
There is no control flow in this header beyond preprocessing. Client code includes this file to make generated vector interfaces available, and generated methods dispatch to op-specific interface implementations or default bodies from the TableGen file.

## Dependencies
Dependencies are intentionally small but include affine maps for transfer permutation maps, vector and shaped type support through builtin types, op interface machinery, and `RewriterBase` for in-place transfer updates.

## Integration Points
Vector dialect ops, transfer-folding patterns, unrolling transforms, and generic vector analyses include this header when they need interface types. It is the bridge between hand-written C++ code and the TableGen definitions in `VectorInterfaces.td`.

## Risks
Because most behavior is generated, missing or stale generated `.h.inc` files will surface as compile failures. Any dependency added to `VectorInterfaces.td` method signatures may require this header to include or forward-declare additional C++ types.

## Test/Build Signals
The primary signal is successful TableGen generation and compilation of vector dialect users. Behavioral coverage is provided by tests of vector unrolling, transfer read/write canonicalization, transfer base updates, broadcasts, masks, and in-bounds handling.
