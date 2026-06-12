# Research: sources/llvm-project/polly/lib/External/isl/isl_val_sioimath.c

## Purpose

`isl_val_sioimath.c` implements chunk import/export helpers for the small-int-optimized IMath backend, where values may be stored in a compact representation and promoted to big integers when needed.

## Important APIs and Data Structures

- `isl_val_int_from_chunks()` imports chunks through `isl_sioimath_reinit_big()` and then attempts demotion with `isl_sioimath_try_demote()`.
- `isl_val_get_abs_num_chunks()` exports the absolute numerator using an `isl_sioimath_scratchspace_t` to obtain a big-integer source.
- `isl_val_n_abs_num_chunks()` computes required chunks with `isl_sioimath_sizeinbase()`.

## Control Flow

Import allocates an `isl_val`, ensures the numerator is represented as a big integer during `impz_import()`, then tries to demote it back to the optimized small form. Export validates rational input, obtains a backend-compatible big argument from the possibly-small numerator, exports chunks, and manually clears zero output. Size computation mirrors export by measuring the numerator's bit length through the small-int-aware helper.

## Dependencies

The file includes `isl_val_private.h` and depends on the small-int IMath backend helpers such as `isl_sioimath_reinit_big`, `isl_sioimath_try_demote`, `isl_sioimath_bigarg_src`, and `isl_sioimath_sizeinbase`.

## Integration Points

This is the chunk API implementation for builds using IMath with `USE_SMALL_INT_OPT`. It preserves the same external `isl_val` chunk behavior as GMP and plain IMath while respecting the backend's compact representation.

## Risks

The promotion/demotion path must not leave `v->n` in an invalid representation. Export must use scratch space correctly because direct big-integer access is not always available. As in other backends, only rational numerators are valid and zero requires explicit chunk clearing.

## Test and Build Signals

Build signals require the small-int IMath backend. Tests should cover values that remain small, values that force promotion, zero, large chunk arrays, and invalid non-rational values, while checking that imported small values can still be demoted.
