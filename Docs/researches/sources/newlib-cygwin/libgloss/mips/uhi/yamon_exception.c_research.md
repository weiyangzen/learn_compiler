# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_exception.c

## Purpose
Provides a YAMON-specific implementation of `__uhi_exception`.

## Important APIs/Data Structures
Exports `__uhi_exception(struct gpctx *ctx, int32_t abi)`, accepting the same context and ABI parameters as the generic UHI exception hook.

## Control Flow
The function handles or reports exception state according to YAMON capabilities and returns an integer status.

## Dependencies
Includes `<stdint.h>` and `<mips/hal.h>`, relying on `struct gpctx` and `_MIPS_HAL_NOMIPS16`.

## Integration Points
Substitutes for the generic UHI exception reporter when linking against YAMON-oriented support objects.

## Risks
YAMON may not support the full UHI exception-reporting contract. Context/ABI decoding must stay compatible with `hal.h`.

## Test/Build Signals
Trigger an exception under YAMON and confirm the monitor receives or handles the context as expected.
