# Research: sources/ninja/src/inline.sh

## Purpose

Converts bytes read from stdin into a C string definition suitable for inclusion in generated source or headers.

## Important APIs/Data Structures

Accepts the output variable name as its first argument, uses `od` to dump hex bytes, `sed` to compact and prefix them as `\x` escapes, then prints `const char name[] = ...;`.

## Control Flow

The script reads all stdin through `od`, transforms whitespace-delimited hex output into quoted escaped lines, and only writes final output after both `od` and `sed` succeed.

## Dependencies

Depends on POSIX shell plus external `od`, `sed`, and `printf` behavior.

## Integration Points

Used by build generation paths that embed text resources directly into C/C++ code.

## Risks

Portability depends on availability and option compatibility of `od -t x1 -A n -v` and the sed expressions. It assumes a valid variable name is provided.

## Test/Build Signals

Build signal is successful generation of compilable `const char` output; command failures exit nonzero before partial output.
