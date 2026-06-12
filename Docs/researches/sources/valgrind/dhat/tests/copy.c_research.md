# Research: sources/valgrind/dhat/tests/copy.c

## Purpose

`copy.c` tests DHAT `--mode=copy` by calling a range of byte and wide-character copy functions. It validates that DHAT's replacement string/memory functions record copy lengths and that allocation functions still work in copy mode.

## Important APIs/data structures

The test calls `memcpy`, `memmove`, optional `mempcpy`, `bcopy`, `strcpy`, `strncpy`, `stpcpy`, `stpncpy`, and `wcscpy`. It also uses `malloc`, `realloc`, and `free` in `test_malloc()`.

## Control flow

`main()` initializes two 1000-byte character buffers and two 250-element wide-character buffers, then calls `f()` one hundred times. `f()` performs ten copy-style calls, with the first two `memcpy` calls duplicated to create round numbers. If `HAVE_MEMPCPY` is unavailable, the test falls back to `memcpy`. After copy calls, `test_malloc()` performs a small allocation/reallocation/free smoke test.

## Dependencies

The test depends on `dh_replace_strmem.c` including Valgrind's shared replacement implementations with `RECORD_COPY` enabled. It includes `../../config.h` for `HAVE_MEMPCPY`. It depends on `copy_CFLAGS = -fno-builtin` in `Makefile.am` to prevent compiler inlining/builtin lowering from bypassing intercepts.

## Integration points

The `copy` target is listed in `Makefile.am` and is filtered by `filter_copy`, which tolerates incidental runtime copies. `dh_test.js` contains a `copy` fixture to validate viewer behavior for `bklt:false`, `bkacc:false`, `"Copied at"`, and total-block sorting.

## Risks

System libraries and compiler transformations can introduce extra copies, making exact totals unstable. Availability of `mempcpy` changes which function records one call site. Wide-character element size can vary by platform, so expected files must account for configured targets.

## Test/build signals

Expected signals are roughly 1,000,000 copied bytes over about 1,000 blocks after filtering, no heap-lifetime/access fields in copy-mode output, and no malloc-related client-call warnings.
