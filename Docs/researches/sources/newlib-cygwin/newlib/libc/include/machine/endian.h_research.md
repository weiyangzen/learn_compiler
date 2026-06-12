# Research: sources/newlib-cygwin/newlib/libc/include/machine/endian.h

## Purpose
This public machine endian header exposes byte-order constants, word-order helpers, byte-swap operations, and internal host/network conversion macros.

## Important APIs/data structures
It defines `_QUAD_HIGHWORD`, `_QUAD_LOWWORD`, BSD-visible `LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, and `BYTE_ORDER`, byte-swap helpers `__bswap16`, `__bswap32`, `__bswap64`, and conversion macros `__htonl`, `__htons`, `__ntohl`, and `__ntohs`.

## Control flow
After including core type and endian helpers, `_BYTE_ORDER` selects high/low 32-bit word positions. GCC builds map byte swaps to builtins; non-GCC builds use inline functions. Network conversion macros become byte swaps on little-endian targets and casts on big-endian targets.

## Dependencies
It includes `<sys/cdefs.h>`, `<sys/_types.h>`, and `<machine/_endian.h>`. It relies on `__uint16_t`, `__uint32_t`, and `__uint64_t` from the type layer.

## Integration points
Networking code, RPC/XDR helpers, binary file parsers, and any code splitting 64-bit quantities use this header. BSD-visible aliases depend on feature-test visibility from `<sys/cdefs.h>`.

## Risks
Incorrect `_BYTE_ORDER` propagation corrupts byte-swapped protocol data. The inline fallback must preserve exact unsigned widths, and the host/network macros can be overridden by defining `__machine_host_to_from_network_defined`.

## Test/build signals
Round-trip tests for byte swaps and host/network conversions are the main signal. Compile checks should cover both GNU builtin and non-builtin paths where possible.
