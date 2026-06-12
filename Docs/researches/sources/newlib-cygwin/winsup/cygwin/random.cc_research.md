# Research: sources/newlib-cygwin/winsup/cygwin/random.cc

## Purpose

`random.cc` provides Cygwin's BSD-derived pseudo-random number APIs: `srandom`, `initstate`, `setstate`, `random`, `rand`, and the `srand` alias. It implements the historical additive feedback generator with selectable state sizes and a fallback linear congruential generator for small state.

## Important APIs/Data Structures

Public APIs are `srandom(unsigned)`, `initstate(unsigned, char *, size_t)`, `setstate(char *)`, `random()`, `rand()`, and `EXPORT_ALIAS(srandom, srand)`.

Important state includes `randtbl`, `state`, `fptr`, `rptr`, `end_ptr`, `rand_type`, `rand_deg`, `rand_sep`, and the `degrees`/`seps` tables. Generator types `TYPE_0` through `TYPE_4` select state breakpoints from 8 to 256 bytes.

## Control Flow

`srandom` locks when threaded and calls `__srandom_unlocked`. Seeding fills the state array with `good_rand`, positions front and rear pointers, and discards initial values to reduce startup correlation.

`initstate` saves the current state encoding, chooses the best generator type based on caller-provided buffer size, points `state` into the buffer, seeds it, encodes the rear pointer and type into the zeroth word, and returns the old state. `setstate` decodes a saved state word, restores generator type and pointer positions, and returns the previous state.

`random` locks, then `__random_unlocked` either advances the trivial generator with `good_rand` or adds rear state into front state, returns the high 31 bits, and wraps both pointers through the state ring. `rand` returns `random()` narrowed to `int`.

## Dependencies

The file depends on Cygwin's `winsup.h`, the global `__isthreaded` flag, SRW locks, FreeBSD libc declarations, `stdio` for historical error messages, and optional `USE_WEAK_SEEDING` compatibility mode.

## Integration Points

This is libc-visible random-number state shared by `random` and `rand`. The `srand` alias preserves the standard API while using the same implementation as `srandom`. Threaded programs serialize access through `rndlock` only when Cygwin is in threaded mode.

## Risks

This is not a cryptographic generator. `initstate` and `setstate` assume caller buffers are properly aligned for `uint32_t`. Corrupted state arrays can select invalid types; the code prints an error but still updates some state fields after the switch. Because state is global, independent libraries can interfere by calling `srandom`, `initstate`, or `setstate`.

## Test/Build Signals

Tests should verify deterministic sequences for known seeds and state sizes, state switching round trips, `rand`/`srand` alias behavior, tiny buffers below `BREAK_0`, threaded serialization, and compatibility expectations when `USE_WEAK_SEEDING` changes. Build signals include successful C++ compilation of the `extern "C"` API block and SRW lock usage.
