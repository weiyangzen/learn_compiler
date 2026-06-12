# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/random_range.h

## Purpose
Declares range parsing and random-selection helpers for integer test parameters.

## Important APIs/data structures
Exports `parse_ranges`, `range_min`, `range_max`, `range_mult`, `random_range`, `random_rangel`, `random_rangell`, `random_range_seed`, and `random_bit`.

## Control flow
Callers parse range strings, query bounds and multipliers, seed PRNG state, and draw bounded random values.

## Dependencies
Implementation is another `libltp` source; depends on libc randomness and caller-provided validation callbacks.

## Integration points
Used by parameterized stress tests that randomize sizes, offsets, counts, or timing.

## Risks
String grammar and error-message ownership are not visible in the header; reproducibility depends on seeding.

## Test/build signals
Build signal is `libltp.a`; runtime signal is tests accepting range arguments.
