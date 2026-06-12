# Research: sources/newlib-cygwin/include/cgen/basic-modes.h

## Purpose
`cgen/basic-modes.h` provides portable integer mode typedefs for CGEN-generated semantics code. It gives instruction semantics a stable vocabulary for 8-, 16-, 32-, and 64-bit signed and unsigned quantities.

## Important APIs/Data Structures
The important typedefs are `QI`/`UQI`, `HI`/`UHI`, `SI`/`USI`, `DI`/`UDI`, plus `INT` and `UINT`. `MAKEDI(hi, lo)` constructs a 64-bit `DI` value from high and low 32-bit halves.

## Control Flow
There is no runtime control flow. Inclusion maps fixed-width integer types from `bfd_stdint.h` into CGEN mode names, and generated semantics code uses those names in arithmetic and conversion macros.

## Dependencies
The only direct include is `bfd_stdint.h`, which supplies `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, and `uint64_t` in the portability style expected by this codebase.

## Integration Points
This header is expected before `cgen/basic-ops.h` or generated CGEN semantic functions that reference mode names. It sits at the boundary between generated simulator/opcodes logic and BFD portability types.

## Risks
`MAKEDI` relies on casts to preserve signed high-half behavior and unsigned low-half behavior; incorrect reimplementation can break sign extension. Consumers must ensure a `BI` boolean/integer mode is defined elsewhere when paired with `basic-ops.h`.

## Test/Build Signals
Build tests should compile CGEN-generated semantic code on hosts with different native integer sizes. Unit-style checks should validate `sizeof` assumptions for each mode and confirm `MAKEDI` results for positive, negative, and high-bit-set halves.
