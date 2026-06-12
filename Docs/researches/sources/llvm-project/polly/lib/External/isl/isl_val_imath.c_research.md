# Research: sources/llvm-project/polly/lib/External/isl/isl_val_imath.c

## Purpose

`isl_val_imath.c` implements chunk import/export helpers for `isl_val` when isl uses the IMath multiprecision backend.

## Important APIs and Data Structures

- `isl_val_int_from_chunks()` imports unsigned little-endian chunks into the numerator of a new integer value.
- `isl_val_get_abs_num_chunks()` exports the absolute numerator into caller-provided chunks.
- `isl_val_n_abs_num_chunks()` reports how many chunks are needed.

## Control Flow

The import function allocates an `isl_val`, calls `impz_import()` into `v->n`, and sets the denominator to one. Export functions validate non-null inputs and require rational values. Size computation uses `impz_sizeinbase(v->n, 2)` rounded up to the requested chunk width. Export uses `impz_export()` and explicitly clears the chunk buffer for zero.

## Dependencies

The file includes `isl_val_private.h` and depends on IMath-compatible `impz_*` functions exposed through the isl integer backend.

## Integration Points

This is the IMath backend counterpart to the GMP and small-int-optimized implementations. It satisfies backend-independent `isl_val` chunk APIs used by callers that serialize large integer numerators.

## Risks

The APIs only handle the absolute numerator of rational values, not denominators or signs. Non-rational values are invalid. As with the GMP implementation, zero requires manual output initialization because backend export may not write any chunks.

## Test and Build Signals

Build signals require IMath backend symbols. Tests should round-trip zero and large multi-chunk numerators, validate chunk counts for boundary bit widths, and confirm invalid non-rational inputs return errors.
