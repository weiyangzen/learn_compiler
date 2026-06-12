# Research: sources/yasm/m4/ax_create_stdint_h.m4

## Purpose
Provides Autoconf Archive logic to generate a portable stdint-compatible header when system headers are incomplete.

## Important APIs/Data Structures
Defines `AX_CHECK_DATA_MODEL`, `AX_CHECK_HEADER_STDINT_X`, `AX_CHECK_HEADER_STDINT_O`, `AX_CHECK_HEADER_STDINT_U`, and `AX_CREATE_STDINT_H`.

## Control Flow
The macros probe type sizes and candidate headers, decide whether native `stdint.h`/`inttypes.h` is usable, and emit a replacement header with typedefs when needed.

## Dependencies
Autoconf compile checks, header checks, and generated-file output.

## Integration Points
Integrates configure-time portability checks with libyasm integer typedef availability.

## Risks
Risk is stale assumptions for unusual data models or generated headers diverging from compiler reality.

## Test/Build Signals
Build signal is configure producing a usable `libyasm-stdint.h`-style header on old platforms.
