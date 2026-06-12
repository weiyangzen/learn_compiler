# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/bits/byteswap.h

## Purpose
Provides NDS32 Linux-specific `<bits/...>` ABI constants, types, or feature declarations included by public libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_BITS_BYTESWAP_H`, `__bswap_constant_16(x)`, `__bswap_16(x)`, `__bswap_constant_32(x)`, `__bswap_32(x)`, `__bswap_constant_64(x)`, `__bswap_64(x); entry points or functions __bswap_16`, `__bswap_32`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is self-contained apart from compiler and kernel definitions already in scope.

## Dependencies
the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
