# Research: sources/valgrind/memcheck/tests/mallinfo.c

## Purpose
Validates Valgrind's replacement allocator reporting through legacy `mallinfo`.

## Important APIs/data structures
Uses `struct mallinfo`, `mallinfo`, `malloc`, `free`, `getopt`, and fields such as `uordblks`, `hblkhd`, `fordblks`, and `arena`.

## Control flow
The program optionally suppresses detailed output with `-q`, allocates forty blocks of growing square sizes, checks reported usage bounds, frees the first half, checks again, then frees the rest.

## Dependencies
Depends on `tests/malloc.h`, `../config.h`, and `HAVE_MALLINFO`. If unsupported, the check function reports that the API is unavailable.

## Integration points
Connects Memcheck's malloc replacement layer with libc allocator-introspection APIs expected by applications.

## Risks
`mallinfo` uses small integer fields on some libc versions and is deprecated in favor of `mallinfo2`. The test uses broad bounds to tolerate allocator overhead.

## Test/build signals
Successful runs print allocator fields unless quiet and end with `Success.` on stderr; exit codes identify failed size or consistency checks.
