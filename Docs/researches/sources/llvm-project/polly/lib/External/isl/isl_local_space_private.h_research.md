# Research: sources/llvm-project/polly/lib/External/isl/isl_local_space_private.h

## Purpose
`isl_local_space_private.h` defines the private `isl_local_space` layout and declares internal helpers for local-space construction, querying, div management, lifting, substitution, and dimensional transformations.

## Important APIs/Data Structures
- `struct isl_local_space { int ref; isl_space *dim; isl_mat *div; }`.
- Declares allocation from space/div matrix, range checks, hashing, space peeking, div add/swap/replace/merge, offsets, knownness, lifting, equal-space checks, realignment, div-constraint recognition, active-variable detection, substitution, preimage, wrapping/reversing, movement, comparison, point lifting, and space checks.

## Control Flow
- Header only, but declarations reveal the intended split: callers use public local-space APIs for normal operations and private helpers for algorithms that need direct div alignment or transformation.

## Dependencies
- Includes `<isl/mat.h>`, `<isl/set.h>`, and `<isl/local_space.h>`.
- Uses `isl_int`, `isl_aff`, `isl_multi_aff`, `isl_point`, `isl_reordering`, and several isl enum/annotation types from included headers.

## Integration Points
- Included by implementation files that need direct access to local-space internals, especially affine, set/map, and LP code.
- Exposes `isl_merge_divs`, which is a key integration point for aligning independent div matrices.

## Risks
- Exposing the struct layout lets private consumers bypass invariants if they edit `dim` or `div` directly.
- Many declarations consume inputs (`__isl_take`), so incorrect ownership assumptions can cause leaks or double frees.
- APIs that move or substitute dimensions must be used with matching spaces and coefficient vector lengths.

## Test/Build Signals
- Build failures catch signature drift between this header and `isl_local_space.c`.
- Behavioral coverage is mostly indirect through affine, set/map, and LP tests using local divisions.
