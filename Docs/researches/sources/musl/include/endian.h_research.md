# Research: sources/musl/include/endian.h

## Purpose
Exposes byte-order constants and host-to/from little- or big-endian conversion helpers for code that serializes integer fields across file, network, and ABI boundaries. The file has 80 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `__bswap32`. Inline helpers include `__bswap16`, `__bswap32`, `__bswap64`. Representative object-like macros/constants include `BIG_ENDIAN`, `LITTLE_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`. Function-like macros include `htobe16`, `be16toh`, `htobe32`, `be32toh`, `htobe64`, `be64toh`, `htole16`, `le16toh`, `htole32`, `le32toh`, `htole64`, `le64toh`, `betoh16`, `betoh32`, `betoh64`, `letoh16`, plus 2 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile. The only executable bodies are static inline helpers, so callers receive simple conversion/classification code at compile time. Several macros perform compile-time dispatch or expression rewriting rather than calling through an out-of-line function.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `uint16_t`, `uint32_t`, `uint64_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
Conversion macros evaluate their arguments once through inline helpers except identity casts; precedence in the 64-bit byte swap is subtle and must remain compatible with constant-expression use expectations.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/endian.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
