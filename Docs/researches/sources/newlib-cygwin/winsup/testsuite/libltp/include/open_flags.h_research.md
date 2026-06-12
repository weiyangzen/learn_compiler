# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/open_flags.h

## Purpose
Declares conversions between `open(2)` flag bitmasks and symbolic text.

## Important APIs/data structures
Declares `openflags2symbols(int, char *, int)` and `parse_open_flags(char *, char **)`.

## Control flow
One path formats recognized flag bits with separators; the reverse parses comma-separated symbols and reports the first bad token.

## Dependencies
Implementation is another `libltp` source listed in `Makefile.am`; depends on platform `O_*` constants.

## Integration points
Used by tests and diagnostics that need readable or configurable open flags.

## Risks
The static flag table must be updated for new platform flags; parser behavior mutates or points into caller-provided strings.

## Test/build signals
Build signal is `libltp.a`; runtime signal is open/creat tests using symbolic flags.
