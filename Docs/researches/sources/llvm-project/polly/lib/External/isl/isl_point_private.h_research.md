# Research: sources/llvm-project/polly/lib/External/isl/isl_point_private.h

## Purpose

`isl_point_private.h` defines the internal representation and helper API for ISL points. It is used by point implementation code and by other ISL internals that need direct access to a point's space or homogeneous coordinate vector.

## Important APIs And Data Structures

- `struct isl_point` contains:
  - `ref`, the reference count.
  - `dim`, the `isl_space` describing parameters and coordinates.
  - `vec`, the homogeneous coordinate vector.
- Constructor and transfer declarations include `isl_point_alloc`, `isl_point_take_space`, `isl_point_restore_space`, `isl_point_take_vec`, and `isl_point_restore_vec`.
- Accessors include `isl_point_peek_space`, `isl_point_peek_vec`, and `isl_point_get_vec`.
- Validation/alignment helpers include `isl_point_check_named_params` and `isl_point_align_params`.

## Control Flow

The header supports ISL's standard ownership model. Callers that only inspect a point use `peek` or `get` APIs. Callers that may mutate internals use `take` to temporarily remove the space or vector when the point is uniquely referenced, then call the corresponding `restore` function. If the point is shared, the implementation returns a copy and preserves the original object.

## Dependencies

The header includes public point, space, and vector declarations from `isl/point.h`, `isl/space.h`, and `isl/vec.h`. It does not include map or set internals, keeping point internals separable from containment and conversion code.

## Integration Points

- `isl_point.c` implements every declaration in this header.
- `isl_polynomial.c` includes this header to evaluate quasi-polynomials at points and to access point spaces/vectors under ISL's private API.
- Membership and scanning code creates points from vectors through `isl_point_alloc`.

## Risks

Direct field access bypasses public validation. Internal users must preserve the invariant that `vec->size` is either zero for a void point or at most `1 + isl_space_dim(dim, isl_dim_all)` for concrete points.

The take/restore APIs depend on callers not mutating the point between the two calls except by freeing it. Violating that convention can leave `dim` or `vec` temporarily null.

## Test And Build Signals

Compilation of `isl_point.c` and `isl_polynomial.c` is the main build signal. Runtime tests should stress copy-on-write by sharing a point, mutating coordinates or alignment, and checking the original still prints/evaluates unchanged.
