# Research: sources/newlib-cygwin/newlib/libc/include/sys/_stdint.h

## Purpose
This helper publishes exact-width, max-width, and pointer-width integer typedefs from Newlib's internal machine type layer.

## Important APIs/data structures
It conditionally typedefs `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, `uint64_t`, plus `intmax_t`, `uintmax_t`, `intptr_t`, and `uintptr_t`. It also sets declaration guard macros such as `_INT8_T_DECLARED`.

## Control flow
Each exact-width typedef appears only when the corresponding `___int*_t_defined` marker exists and the public typedef has not already been declared.

## Dependencies
It includes `<machine/_default_types.h>`.

## Integration points
`stdint.h` includes this file to expose public fixed-width names. Other system headers may rely on the declaration guard macros to avoid duplicate typedefs.

## Risks
If the internal type layer fails to define a width marker, the public exact-width typedef will be absent. Duplicate declaration guards must remain synchronized with other headers.

## Test/build signals
Compile-time assertions should verify exact-width typedef availability and sizes on supported targets, plus successful repeated inclusion with other type headers.
