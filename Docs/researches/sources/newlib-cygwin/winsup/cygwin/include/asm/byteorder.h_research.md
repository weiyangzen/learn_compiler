# Research: sources/newlib-cygwin/winsup/cygwin/include/asm/byteorder.h

## Purpose
Defines little-endian byte-order compatibility macros and network/host byte-order function declarations for Cygwin's Linux-style asm include surface.

## Important APIs/Data Structures
The header declares `ntohl`, `ntohs`, `htonl`, and `htons`; defines `__LITTLE_ENDIAN_BITFIELD`; provides constant-folding macros `__constant_ntohl`, `__constant_ntohs`, `__constant_htonl`, and `__constant_htons`; and optionally maps public functions to inline/internal variants when optimizing.

## Control Flow
There is no runtime control flow in the header. Compile-time selection uses `__OPTIMIZE__`, `__NO_INLINE__`, and `__builtin_constant_p`.

## Dependencies
It includes `<stdint.h>` and `<machine/endian.h>`, and uses C linkage for C++.

## Integration Points
Networking and Linux-compatible code can include this for byte swapping and bitfield-endian markers. The optimized macros expect `__ntohl`, `__ntohs`, `__htonl`, and `__htons` to be available through the broader include environment.

## Risks
The target is assumed little-endian. The optimized macro branch can expose missing internal byte-order helpers if included without the expected surrounding headers.

## Test/Build Signals
Compile optimized and non-optimized consumers. Unit tests should verify constant conversions for representative 16-bit and 32-bit values and normal `hton*`/`ntoh*` linkage.
