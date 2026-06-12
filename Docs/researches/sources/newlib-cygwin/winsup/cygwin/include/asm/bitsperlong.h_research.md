# Research: sources/newlib-cygwin/winsup/cygwin/include/asm/bitsperlong.h

## Purpose
Provides Linux-compatible `__BITS_PER_LONG` for Cygwin asm headers.

## Important APIs/Data Structures
The only exported definition is `#define __BITS_PER_LONG 64`.

## Control Flow
There is no runtime control flow.

## Dependencies
The header is self-contained.

## Integration Points
Linux-compatibility headers include this to size long-dependent types and constants.

## Risks
The value is hard-coded to 64. Any unsupported 32-bit target or ABI variant would require revisiting this compatibility header.

## Test/Build Signals
Compile consumers that include `<asm/bitsperlong.h>` and assert `__BITS_PER_LONG == 64` for the supported Cygwin target.
