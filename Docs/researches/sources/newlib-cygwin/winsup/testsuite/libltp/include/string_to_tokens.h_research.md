# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/string_to_tokens.h

## Purpose
Declares a destructive tokenization helper for separator-delimited strings.

## Important APIs/data structures
Declares `string_to_tokens(char *, char **, int, char *)`, which fills an array with token pointers and NULL terminates it.

## Control flow
The helper uses `strtok`, replacing separators in the input string with NUL bytes and returning token pointers into that same buffer.

## Dependencies
Implementation is another `libltp` source; depends on libc `strtok`.

## Integration points
Used by option parsers and helper libraries to split user-provided lists.

## Risks
Not reentrant or thread-safe because of `strtok`; mutates input and is bounded by caller-provided array size.

## Test/build signals
Build signal is `libltp.a`; runtime signal is parsing list options.
