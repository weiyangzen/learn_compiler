# Research: sources/uclibc-ng/utils/bswap.h

## Purpose
Provides host byte-swap helpers for utility programs on systems that may lack usable `<byteswap.h>`.

## Important APIs/Data Structures
- On Linux, includes `<byteswap.h>`.
- Otherwise defines inline `bswap_16`, `bswap_32`, and `bswap_64`.
- Uses `_uswap_64` macro to attach `ull` suffix under GCC.

## Control Flow
No runtime branching beyond inline arithmetic; all byte swaps are bit-mask and shift expressions.

## Dependencies
Requires integer types such as `uint16_t`, `uint32_t`, and `uint64_t` to be declared by including code or platform headers.

## Integration Points
Used by ELF/cache utilities such as `ldconfig.c` and `ldd.c` through `porting.h` or direct inclusion paths to handle cross-endian metadata.

## Risks
The fallback header is not self-contained because it does not include `<stdint.h>`. The non-GCC 64-bit constant path depends on compiler support for unsuffixed 64-bit constants.

## Test/Build Signals
Compile on Linux and non-Linux host configurations. Unit checks should verify known byte-swap values for 16/32/64-bit inputs.
