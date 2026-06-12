# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_exception.c

## Purpose
Reports an unhandled exception context to a UHI host.

## Important APIs/Data Structures
Exports `__uhi_exception(struct gpctx *ctx, int32_t abi)`. Uses operation `__MIPS_UHI_EXCEPTION`, `$4` for context, `$5` for ABI, `$25` for operation, `$2` for return, and `$3` for secondary return/errno-like data.

## Control Flow
The function binds parameters to registers, issues the UHI trap, and returns the host's primary result.

## Dependencies
Includes `<stdint.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`. Depends on `struct gpctx` and UHI ABI numbers from `hal.h`.

## Integration Points
Called by fallback exception handling paths to hand off unhandled exceptions to the simulator or boot firmware.

## Risks
Incorrect `abi` values or mismatched `gpctx` layout can make the host decode register state incorrectly. Behavior depends entirely on host-side UHI support.

## Test/Build Signals
Trigger representative exceptions under a UHI-aware simulator and confirm context registers and ABI are reported correctly.
