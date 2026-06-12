# Research: sources/newlib-cygwin/libgloss/pru/inbyte.c

## Purpose
Provides a PRU single-character input helper on top of `_read`.

## Important APIs/Data Structures
Exports `inbyte()` and imports `_read(int fd, void *b, size_t count)`.

## Control Flow
Allocates a one-byte local buffer, calls `_read` for one byte from the standard input descriptor, and returns the character.

## Dependencies
Depends on PRU `_read` being provided by syscall veneers or semihost/simulator support.

## Integration Points
Used by simple console helpers and generic libgloss code expecting `inbyte`.

## Risks
Blocks or returns undefined-looking data if `_read` fails and the caller does not inspect errors.

## Test/Build Signals
Successful link against `_read` and interactive byte input are the practical signals.
