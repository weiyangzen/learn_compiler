# Research: sources/valgrind/dhat/tests/ad-hoc.c

## Purpose

`ad-hoc.c` tests DHAT's ad-hoc mode client request path. It emits weighted events at multiple call sites so DHAT can report synthetic event totals by program point, and it also checks that ordinary allocation functions still work while `--mode=ad-hoc` is active.

## Important APIs/data structures

- `DHAT_AD_HOC_EVENT(weight)` comes from `dhat/dhat.h`.
- Functions `g()` and `f()` create nested call contexts for event attribution.
- Standard `malloc`, `realloc`, and `free` are used as a smoke test in ad-hoc mode.

## Control flow

`g()` records an event of weight 30. `f()` calls `g()`, records weight 20, and calls `g()` again. `main()` calls `f()`, records weight 10, calls `f()` again, then performs a malloc/realloc/free cycle. The event sequence produces repeated program points with known weights and stack frames.

## Dependencies

The test depends on `dhat.h` client requests and `dh_main.c` handling `VG_USERREQ__DHAT_AD_HOC_EVENT` only when `clo_mode == AdHoc`. It also depends on malloc replacement behavior not breaking basic allocation in non-heap profiling modes.

## Integration points

`Makefile.am` builds this as `ad-hoc` and distributes `ad-hoc.vgtest` plus `ad-hoc.stderr.exp`. `dh_test.js` contains an `ad_hoc` fixture that validates viewer text for event units and the `"Occurred at"` verb.

## Risks

If the test is accidentally run in heap mode, the ad-hoc requests are ignored. If allocation replacement short-circuits incorrectly in ad-hoc mode, the smoke malloc block can trigger Valgrind client-call warnings or crashes.

## Test/build signals

Expected runtime signals are DHAT totals expressed as units/events instead of bytes/blocks, multiple event program points matching the function call structure, and absence of malloc-related warnings in ad-hoc mode.
