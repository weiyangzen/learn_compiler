# Research: sources/newlib-cygwin/winsup/cygwin/include/endian.h

## Purpose
Exposes byte-order constants and host/network conversion macros using Cygwin/Newlib machine endian definitions.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`, `__LONG_LONG_PAIR(HI, LO)`, `htobe16(x)`, `htobe32(x)`, `htobe64(x)`, `be16toh(x)`, `be32toh(x)`, `be64toh(x)`, `htole16(x)`, `htole32(x)`, `htole64(x)`, `le16toh(x)`, `le32toh(x)`, `le64toh(x)`. The header role is public C/POSIX compatibility include.

## Control Flow
At compile time, the include path enters through the `_ENDIAN_H_` guard; then imports `sys/config.h`, `machine/endian.h`, `bits/byteswap.h` before exposing local declarations; conditional blocks gate declarations on `_ENDIAN_H_`, `LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`, and 3 more; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/config.h`, `machine/endian.h`, `bits/byteswap.h`.

## Integration Points
Integrates at compile time by supplying constants, typedefs, and layout definitions consumed by adjacent public headers and application source.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
