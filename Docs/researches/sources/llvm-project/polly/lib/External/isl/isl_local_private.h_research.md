# Research: sources/llvm-project/polly/lib/External/isl/isl_local_private.h

## Purpose
`isl_local_private.h` exposes the private constructor that wraps an `isl_mat` as an `isl_local`.

## Important APIs/Data Structures
- Declares `isl_local_alloc_from_mat(__isl_take isl_mat *mat)`.
- Includes `isl_local.h` for the `isl_local` typedef and public local operations.

## Control Flow
- No runtime flow in the header.

## Dependencies
- Depends on `isl_local.h` and the matrix ownership model.

## Integration Points
- Used by implementation files that build or transform div matrices and need to return them through the `isl_local` abstraction.
- Keeps raw matrix construction out of the broader public local header.

## Risks
- Because the constructor simply treats the matrix as an `isl_local`, callers must provide a correctly shaped div matrix.
- Misuse can bypass validation normally enforced by higher-level local-space constructors.

## Test/Build Signals
- Compile checks ensure the private declaration matches `isl_local.c`.
- Matrix-shape issues are caught only by downstream operations, so tests should exercise constructed locals through dimension and knownness APIs.
