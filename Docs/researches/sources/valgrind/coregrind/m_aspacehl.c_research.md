# Research: sources/valgrind/coregrind/m_aspacehl.c

## Purpose

This file provides a small high-level helper layered over the address-space manager. Its only implemented service returns a dynamically allocated vector of segment start addresses matching a caller-supplied segment-kind mask.

## Important APIs/Data Structures

- `VG_(get_segment_starts)(UInt kind_mask, Int* n_acquired)` allocates and returns an `Addr*` array containing starts of segments whose kind matches `kind_mask`.
- It calls the lower-level `VG_(am_get_segment_starts)(kind_mask, starts, n_starts)`, whose contract returns a non-negative count on success or a negative required size when the buffer is too small.
- It uses `VG_(malloc)` and `VG_(free)` from the core malloc/free module, so the caller owns the returned vector and must free it.

The data involved is simple: `Addr` entries and an output count. The semantic meaning of `kind_mask` comes from aspacemgr `SegKind` bit values.

## Control Flow

The function starts with a one-element candidate buffer. It calls `VG_(am_get_segment_starts)`. If the result is negative, the buffer is too small, so it frees the buffer, doubles the candidate size, and retries. When the lower-level call succeeds, the returned count is stored in `*n_acquired`, and the buffer is returned to the caller.

## Dependencies

This file depends on `pub_core_aspacemgr.h` for the low-level segment query, `pub_core_mallocfree.h` for dynamic allocation, and `pub_core_aspacehl.h` for its public declaration.

## Integration Points

The function is a convenience API for callers that need a stable snapshot-like list of segment starts without manually handling the retry protocol required by `VG_(am_get_segment_starts)`. It intentionally does allocation outside aspacemgr, preserving the lower-level manager's avoidance of allocation-induced segment changes.

## Risks

- The retry loop assumes the required segment count will eventually fit after repeated doubling. Extreme concurrent segment growth could cause repeated retries, though Valgrind core execution is generally controlled.
- Callers must free the returned array with `VG_(free)`.
- The result is only as current as the successful lower-level query; later mapping changes are not reflected.
- `n_acquired` must be a valid pointer; this function does not guard against `NULL`.

## Test/Build Signals

Tests should verify that the helper returns the same count and starts as the lower-level aspacemgr query for selected masks, handles more than one segment by retrying, and returns caller-freeable storage. Build coverage is minimal but requires malloc/free and aspacemgr to be available because the file is explicitly layered above both.
