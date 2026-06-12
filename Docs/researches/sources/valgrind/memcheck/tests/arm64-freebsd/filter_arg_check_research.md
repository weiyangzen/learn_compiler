# Research: sources/valgrind/memcheck/tests/arm64-freebsd/filter_arg_check

## Purpose
This filter extracts and stabilizes the `sendfile` syscall trace from verbose arm64 FreeBSD scalar argument checking output.

## Important APIs/Data Structures
The pipeline uses `grep "SYSCALL.*sendfile"`, `sed` to strip Valgrind prefixes, `awk` to reduce field nine to low hex digits, and `sed -E` to mask bracketed numeric IDs.

## Control Flow
Only sendfile trace lines survive. Variable prefix/address/ID details are normalized before comparison.

## Dependencies
It depends on POSIX shell tools and Valgrind syscall trace formatting. The comments describe FreeBSD `sendfile`'s seven-argument signature.

## Integration Points
Used by `arm64-freebsd/scalar_arg_check.vgtest`. It is effectively the same normalization logic as the amd64 FreeBSD variant.

## Risks
The comment still mentions amd64, but the script is used in arm64 FreeBSD. Field-based parsing can break if trace output changes.

## Test/Build Signals
Expected output should contain one normalized `sendfile` trace line with known argument values and masked variable fields.
