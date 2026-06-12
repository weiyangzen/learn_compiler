# Research: sources/valgrind/memcheck/tests/mips64/filter_stderr

## Purpose
Normalizes MIPS64 test stderr before comparison with expected files.

## Important APIs/data structures
Shell pipeline invoking `../filter_stderr "$@"` and `sed`.

## Control flow
Delegates to the shared stderr filter, then uses `sed` to replace location-specific `posix_fadvise64.c` stack text with `...`.

## Dependencies
Depends on `/bin/sh`, `../filter_stderr`, and `sed`.

## Integration points
Connects MIPS64 expected-output comparison to common filtering while removing unstable source-location details.

## Risks
The sed expression is tailored to a specific wording pattern; output format changes could leave unstable text unfiltered.

## Test/build signals
Filtered stderr should match the local `.stderr.exp` files by hiding volatile fadvise64 source location text.
