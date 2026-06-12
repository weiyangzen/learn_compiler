# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_entry.S

## Purpose
Exception vector entry table and general context save/restore path for HAL-managed MIPS exceptions.

## Important APIs/data structures
Exports `__exception_entry`, `__exception_save`, `__exception_restore`, and `__gpctx_load_eret`. Uses `struct gpctx` layout macros from `<mips/ctx.S>` and weak handler symbols such as `_mips_tlb_refill`, `_mips_general_exception`, and `_mips_handle_exception`.

## Control flow
Vector slots at offsets 0, 0x80, 0x100, and 0x180 branch to weak handlers or loops. General exception entry saves context on the user stack, records BadVAddr/BadInstr/Cause, clears EXL for nesting, calls `_mips_handle_exception`, then restore code reloads the context and executes `eret`.

## Dependencies
Depends on MIPS vector layout, CP0 registers, context macros, and exception handler C code.

## Integration points
Installed at EBASE by `mips_excpt_register.S` and consumed by `mips_excpt_handler.c`.

## Risks
Saving context on a corrupt user stack may fail. Nested exceptions are enabled by clearing EXL, increasing reentrancy requirements for handlers.

## Test/build signals
Validate vector offsets in the link map, trigger representative exceptions, and confirm context contents and `eret` restoration.
