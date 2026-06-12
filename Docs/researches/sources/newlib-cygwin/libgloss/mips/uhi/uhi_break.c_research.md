# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_break.c

## Purpose
Forwards a breakpoint exception context to the UHI boot environment.

## Important APIs/Data Structures
Exports `__uhi_break(struct gpctx *ctx)`. Uses `struct gpctx` from `hal.h`, operation `__MIPS_UHI_BREAK`, `$4` for context, `$25` for operation, and `$2` for return value.

## Control Flow
The wrapper loads the context pointer and operation into the mandated registers, executes the UHI syscall trap, and returns `$2`, which indicates whether the breakpoint was handled.

## Dependencies
Includes `<stdint.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Declared weakly in `hal.h`; exception handlers can call it when a breakpoint should be delegated to the boot monitor.

## Risks
The context layout must match the boot environment's expectation. If `__uhi_break` is weak and absent in another link mode, callers need fallback behavior.

## Test/Build Signals
Build with exception code that triggers a breakpoint and confirm the UHI host returns handled/unhandled status correctly.
