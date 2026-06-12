# Research: sources/uclibc-ng/include/endian.h

## Purpose
`endian.h` exposes byte-order constants and host-to/from-endian conversion macros for uClibc-ng. It bridges public BSD-style names such as `BYTE_ORDER` with internal names such as `__BYTE_ORDER`.

## Important APIs/data structures
The main definitions are `__LITTLE_ENDIAN`, `__BIG_ENDIAN`, `__PDP_ENDIAN`, `__BYTE_ORDER`, `__FLOAT_WORD_ORDER`, `and __LONG_LONG_PAIR(HI`, `LO). Under __USE_BSD`, `it exports LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`, `and conversion macros htobe16`, `htole16`, `be16toh`, `le16toh`, `plus 32-bit and 64-bit variants. When _LIBC is set`, `it also defines offset splitting helpers such as OFF_HI_LO and OFF64_HI_LO`.

## Control flow
The header includes `<features.h>`, then `<bits/endian.h>` to obtain the target architecture byte order. It defaults floating-point word order to byte order unless the architecture overrides it. Conditional blocks then expose BSD user-facing names and select either identity conversions or `byteswap.h` routines based on `__BYTE_ORDER`.

## Dependencies
It depends on `<features.h>`, `target-specific <bits/endian.h>`, `and`, `for BSD conversion macros`, `<byteswap.h>. Internal offset helpers also depend on <stdint.h> when _LIBC` and not assembler.

## Integration points
This header is used by binary format code, network/protocol code, filesystem structures, and `ieee754.h`. `__LONG_LONG_PAIR` is a common layout helper for endian-sensitive structs split into high and low words.

## Risks
An incorrect `bits/endian.h` value corrupts every macro in this header. The conversion macros evaluate their argument through either identity or byteswap expressions, so callers should avoid side effects. Floating-point word order can differ from integer byte order on some targets, making `__FLOAT_WORD_ORDER` important for consumers like `ieee754.h`.

## Test/build signals
Compile tests should include this header with default, BSD, and internal `_LIBC` feature sets. Runtime or preprocessor checks should verify that `htobe*` and `le*toh` produce expected values on little- and big-endian targets and that `__LONG_LONG_PAIR` orders words correctly.
