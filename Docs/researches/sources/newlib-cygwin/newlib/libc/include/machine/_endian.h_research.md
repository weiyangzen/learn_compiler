# Research: sources/newlib-cygwin/newlib/libc/include/machine/_endian.h

## Purpose
This private endian helper establishes Newlib's internal byte-order constants and default `_BYTE_ORDER`. It is intentionally not a public include target and errors unless included through `<machine/endian.h>`.

## Important APIs/data structures
It defines `_LITTLE_ENDIAN`, `_BIG_ENDIAN`, `_PDP_ENDIAN`, and `_BYTE_ORDER`. On PowerPC it undefines GCC-provided `_BIG_ENDIAN` and `_LITTLE_ENDIAN` macros first to avoid conflicting meanings.

## Control flow
The include guard requirement checks `__MACHINE_ENDIAN_H__`. After including `<sys/config.h>`, conditional blocks define missing endian constants and choose little-endian byte order when `__IEEE_LITTLE_ENDIAN` or `__IEEE_BYTES_LITTLE_ENDIAN` is set; otherwise the default is big-endian.

## Dependencies
The header depends on `<sys/config.h>` and on floating-point endian markers normally established by `machine/ieeefp.h` or target configuration.

## Integration points
`machine/endian.h` imports this file, then publishes BSD-visible aliases and byte-swap/network conversion helpers. Code that uses `_BYTE_ORDER` or `_QUAD_HIGHWORD` indirectly depends on this selection.

## Risks
The fallback-to-big-endian rule is risky for targets that fail to define the expected IEEE endian macros. PowerPC macro cleanup can also surprise code that expected compiler `_BIG_ENDIAN` or `_LITTLE_ENDIAN` values before including this header.

## Test/build signals
Preprocessing `<machine/endian.h>` on each target should show exactly one `_BYTE_ORDER` value. Byte-swap tests, network-order round trips, and structure layout tests for split 64-bit words provide practical validation.
