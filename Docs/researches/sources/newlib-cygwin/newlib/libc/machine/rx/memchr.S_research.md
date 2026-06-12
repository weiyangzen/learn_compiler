# Research: sources/newlib-cygwin/newlib/libc/machine/rx/memchr.S

## Purpose
Implements RX `_memchr`.

## Important APIs/data structures
Exports `_memchr`. Arguments are `r1` source, `r2` byte, and `r3` length; return is in `r1`.

## Control flow
When string instructions are disallowed, it loops bytewise until length is zero or a match is found. Otherwise it uses `suntil.b`, adjusts the pointer back from the post-incremented match address, and returns null on no match.

## Dependencies
Depends on RX string instructions unless `__RX_DISALLOW_STRING_INSNS__` is defined.

## Integration points
Compiled via `rx/Makefile.inc` as libc `memchr`.

## Risks
The string-instruction path has special zero-length handling because `suntil.b` would not set flags. I/O-space prefetch concerns motivate the fallback path.

## Test/build signals
Tests should cover zero length, first/last match, no match, high-bit byte values, and builds with/without string instructions.
