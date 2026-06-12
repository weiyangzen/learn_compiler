# Research: sources/valgrind/none/tests/solaris/proc_auxv.c

## Purpose
Validates that Solaris `/proc/{self,pid}/auxv` exposes the same auxiliary vector as the process startup image and that `AT_SUN_EXECNAME` is usable.

## Important APIs/Data Structures
`auxv_t`, `fopen`, `fread`, `memcmp`, `getpid`, `access`, `AT_NULL`, and `AT_SUN_EXECNAME` are the important APIs/data structures.

## Control Flow
`main` finds the aux vector immediately after `envp`, compares the procfs auxv stream for self and pid paths entry-by-entry, then scans for a readable/executable `AT_SUN_EXECNAME` path.

## Dependencies
Depends on Solaris `<sys/auxv.h>`, procfs auxv files, and the ABI layout of environment strings followed by auxv entries.

## Integration Points
Tests Valgrind procfs emulation and startup auxv preservation.

## Risks
The raw memcmp requires exact auxv ordering and values. Any legitimate kernel or Valgrind normalization difference can fail the test even if consumer behavior is acceptable.

## Test/Build Signals
Passes with exit code 0 and no diagnostics. Failures print mismatched auxv entries or invalid execname details.
