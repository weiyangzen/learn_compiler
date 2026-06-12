# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/pattern.h

## Purpose
Declares generic repeated-pattern fill and validation helpers.

## Important APIs/data structures
Declares `pattern_check(char *, int, char *, int, int)` and `pattern_fill(char *, int, char *, int, int)`.

## Control flow
Fill writes repeated and optionally rotated patterns; check validates a buffer by comparing repeated regions against the expected pattern.

## Dependencies
Implementation is another `libltp` source and uses memory copy/compare operations.

## Integration points
Shared by I/O tests that need arbitrary deterministic patterns.

## Risks
No validation is promised, so zero pattern length or invalid buffers are caller bugs; comments contain a typo around shift modulo but intended behavior is modulo pattern length.

## Test/build signals
Built into `libltp.a`; runtime signal is file/memory tests using pattern helpers.
