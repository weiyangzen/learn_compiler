# Research: sources/valgrind/memcheck/tests/mallinfo2.c

## Purpose
Validates Valgrind's replacement allocator reporting through `mallinfo2`, the size_t-based successor to `mallinfo`.

## Important APIs/data structures
Uses `struct mallinfo2`, `mallinfo2`, heap allocation/free loops, and the same allocator accounting fields as `mallinfo.c`.

## Control flow
The program parses optional `-q`, allocates forty blocks of increasing sizes, checks reported used memory, frees half and rechecks reduced bounds, then frees remaining blocks and reports success.

## Dependencies
Depends on `tests/malloc.h`, `../config.h`, and the `HAVE_MALLINFO2` feature macro.

## Integration points
Exercises Memcheck allocator accounting exposed through modern libc introspection.

## Risks
When `mallinfo2` is unavailable the fallback message still mentions `mallinfo`, so expected output must account for that text. Allocator overhead tolerance is intentionally loose.

## Test/build signals
`Success.` indicates all accounting sanity checks passed; nonzero exits distinguish undercount, overcount, and consistency failures.
