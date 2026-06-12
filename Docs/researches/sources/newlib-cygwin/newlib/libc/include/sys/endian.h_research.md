# Research: sources/newlib-cygwin/newlib/libc/include/sys/endian.h

## Purpose
This BSD-compatible header exposes byte-order conversion macros and unaligned byte encode/decode helpers. It bridges target byte order from `machine/endian.h` with public integer typedefs and portable little/big-endian transformations.

## Important APIs/Data Structures
It conditionally declares `uint8_t`, `uint16_t`, `uint32_t`, and `uint64_t`, maps `bswap16/32/64` to machine byte-swap helpers, defines host-to/from big/little-endian macros such as `htobe32` and `le64toh`, and provides static inline `be16dec`, `be32enc`, `le64dec`, and related helpers.

## Control Flow
Preprocessor branches select no-op conversions versus byte swaps based on `_BYTE_ORDER`. Inline decode helpers build integers by shifting bytes from `const unsigned char *`; encode helpers write shifted byte slices into `unsigned char *`.

## Dependencies
It includes `sys/cdefs.h`, `sys/_types.h`, and `machine/endian.h`. It requires machine definitions for byte order and byte-swap primitives.

## Integration Points
Networking, filesystem, archive, object-format, and protocol code can use these helpers without depending on alignment-safe loads. BSD compatibility consumers expect these names from `<sys/endian.h>`.

## Risks
Incorrect `_BYTE_ORDER` or byte-swap definitions corrupt serialized data. The helpers intentionally operate byte-by-byte, but caller-provided pointers must still be valid for the number of bytes accessed. Typedef guards must not conflict with `<stdint.h>`.

## Test/Build Signals
Unit tests should verify every conversion macro and encode/decode helper under little-endian and big-endian builds or simulation. Header compile tests should include `<stdint.h>` before and after this header to catch duplicate typedef issues.
