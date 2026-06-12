# Research: sources/llvm-project/polly/lib/External/isl/isl_val_private.h

## Purpose

`isl_val_private.h` defines the private scalar value representation and internal helpers used by `isl_val.c`, vector code, backend conversion code, and generic multi templates.

## Important APIs and Data Structures

- `struct isl_val` contains reference count, context pointer, numerator `isl_int n`, and denominator `isl_int d`.
- Special encodings are documented in the header: `1/0` for positive infinity, `-1/0` for negative infinity, and `0/0` for NaN.
- Internal constructors and mutators include `isl_val_alloc()`, `isl_val_normalize()`, integer/rational constructors from `isl_int`, and `isl_val_cow()`.
- Internal arithmetic callbacks include scale, scale-down, modulo, and plain equality.
- Dimension no-op hooks support instantiating generic multi templates for `isl_val`.

## Control Flow

The header has no executable flow, but it establishes invariants used by implementations: rational values should be normalized before public exposure, and denominator zero identifies non-rational special values. It also includes `isl_list_templ.h` and `isl_multi_templ.h` after defining `EL` and `BASE`, causing list and multi declarations for values to be generated.

## Dependencies

The header includes `isl_int.h`, public `isl/val.h`, `isl/local_space.h`, and `isl_reordering.h`. It depends on the active isl integer backend through `isl_int`.

## Integration Points

This file is the private contract between scalar value operations, vectors, affine/multi templates, and backend-specific conversion files. It lets generic templates treat `isl_val` as a base element even though a scalar has no associated dimensions.

## Risks

Changing the special-value encoding would require updates across arithmetic, comparison, printing, and backend conversion code. Because numerator and denominator are exposed to private users, new code can bypass normalization or reference-count discipline if it writes fields directly.

## Test and Build Signals

Build signals include successful generation of list and multi declarations. Behavioral signals come from `isl_val.c` tests for normalization, special values, arithmetic, hashing, printing, and generic `isl_multi_val` operations.
