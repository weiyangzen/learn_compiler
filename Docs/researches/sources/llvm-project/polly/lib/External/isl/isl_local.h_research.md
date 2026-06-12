# Research: sources/llvm-project/polly/lib/External/isl/isl_local.h

## Purpose
`isl_local.h` declares the internal `isl_local` API for manipulating local integer divisions represented as matrices.

## Important APIs/Data Structures
- `typedef isl_mat isl_local` makes local variables a matrix-level abstraction.
- Declares copy/free, div knownness checks, comparison, div offset, reordering, variable movement, involvement checks, and point-vector extension APIs.

## Control Flow
- This header has no runtime flow; it publishes the operations implemented in `isl_local.c`.

## Dependencies
- Includes `<isl/mat.h>` and `<isl_reordering.h>`.
- Uses isl ownership annotations and `enum isl_dim_type`.

## Integration Points
- Included by `isl_local_space_private.h`/`isl_local_space.c` and other private isl components that need div-matrix manipulation.
- Provides the lower-level API beneath `isl_local_space`, which adds an explicit `isl_space`.

## Risks
- Since `isl_local` aliases `isl_mat`, callers must not assume it is a distinct allocation type.
- APIs use matrix positions and dimension types with limited supported cases; invalid dimension types are rejected by implementations.

## Test/Build Signals
- Compile-time signal is agreement between this header and `isl_local.c`.
- Behavioral coverage comes through local-space and affine/set tests that create, move, query, and evaluate local divs.
