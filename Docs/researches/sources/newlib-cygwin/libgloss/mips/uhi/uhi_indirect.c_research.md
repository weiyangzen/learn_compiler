# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_indirect.c

## Purpose
Invokes a UHI operation indirectly using an already prepared general-purpose context.

## Important APIs/Data Structures
Exports `__uhi_indirect(struct gpctx *ctx)`, taking a pointer to the saved register context defined by `hal.h`.

## Control Flow
The function passes the context pointer to the UHI trap path and returns the resulting status. It allows exception code to ask the boot/UHI layer to perform an operation on behalf of a captured context.

## Dependencies
Includes `<mips/hal.h>`, relying on `struct gpctx`, `_MIPS_HAL_NOMIPS16`, and the UHI syscall mechanism.

## Integration Points
Declared in `hal.h` and used by exception dispatch paths that emulate or forward UHI operations from trapped code.

## Risks
The host interprets registers from `gpctx`; stale or partially saved contexts can cause the wrong operation or arguments to be used.

## Test/Build Signals
Exercise an indirect UHI operation from an exception path and verify the context registers are updated as expected after return.
