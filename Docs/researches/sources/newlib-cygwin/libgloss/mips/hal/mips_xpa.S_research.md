# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_xpa.S

## Purpose
Captures extended physical addressing state for exception contexts, specifically the high/low parts of BadVAddr when XPA/LPA is enabled.

## Important APIs/data structures
Exports `_xpa_save`. Uses linked context ID `LINKCTX_TYPE_XPA` and `XPACTX_BADVADDR` storage.

## Control flow
The function clears the next context pointer, checks Config3 LPA support and PageGrain ELPA enablement, returns zero if unavailable, otherwise reads BadVAddr low and high halves with XPA instructions, stores them in endian-correct order, writes the context ID, and returns it.

## Dependencies
Depends on MIPS XPA assembler mode, CP0 Config3/PageGrain/BadVAddr registers, byte-order macros, and HAL context layout.

## Integration points
Optional context saver chained with exception handling so fault addresses above the normal address width are preserved.

## Risks
The code only saves state; no corresponding load routine appears in this file. XPA instructions must not assemble or execute on unsupported targets.

## Test/build signals
Assemble with XPA support and run exception tests with ELPA enabled, verifying 64-bit BadVAddr storage on both endian modes.
