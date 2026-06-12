# Research: sources/valgrind/none/tests/solaris/proc_auxv_multiple.c

## Purpose
Checks that multiple simultaneous descriptors for `/proc/self/auxv` keep independent file positions.

## Important APIs/Data Structures
`open`, `read`, `close`, `auxv_t`, `memcmp`, and a robust `read_entry` loop over partial reads are central.

## Control Flow
The test opens auxv once, reads two entries, opens it again, reads two more entries from the first descriptor, reads four from the second descriptor, then compares both four-entry vectors.

## Dependencies
Depends on Solaris procfs auxv support and independent per-file descriptor state.

## Integration Points
Targets Valgrind procfs emulation of pseudo-file open instances.

## Risks
It only compares the first four entries, so it is a focused regression rather than a full auxv validator. Partial-read handling is robust, but EOF before four entries is fatal.

## Test/Build Signals
Exit code 0 with no output indicates descriptor state is independent.
