# Research: sources/newlib-cygwin/newlib/libc/include/sys/_locale.h

## Purpose
This header defines the opaque POSIX locale handle type for userspace.

## Important APIs/data structures
It forward-declares `struct __locale_t` and typedefs `locale_t` as a pointer to that struct.

## Control flow
The include guard wraps a simple declaration block.

## Dependencies
It includes `<newlib.h>` and `<sys/config.h>`, allowing configuration to affect locale support elsewhere.

## Integration points
`stdlib.h`, `string.h`, `strings.h`, and other locale-aware headers use `locale_t` in function prototypes.

## Risks
The type is intentionally opaque; exposing structure contents here would lock ABI and implementation details. Missing this typedef breaks locale-aware prototypes.

## Test/build signals
Compile tests should include headers declaring `_l` locale variants and verify `locale_t` is available without exposing its layout.
