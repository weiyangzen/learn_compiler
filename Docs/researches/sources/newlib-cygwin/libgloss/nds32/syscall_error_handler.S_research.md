# Research: sources/newlib-cygwin/libgloss/nds32/syscall_error_handler.S

## Purpose
This NDS32 helper centralizes normal syscall error handling for `SYS_WRAPPER` generated functions.

## Important APIs/Data Structures
Important symbols: `__syscall_error_handler`. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
It treats a return value of `-1` as failure, issues `SYS_geterr`, writes the error code into `_impure_ptr->_errno`, restores `-1`, and returns; other values pass through.

## Dependencies
It depends on `SYS_geterr`, `_impure_ptr`, and the normal NDS32 simulator syscall ABI.

## Integration Points
Every normal-mode `SYS_WRAPPER` jumps here after issuing its syscall.

## Risks
A broken `SYS_geterr` or incorrect `_impure_ptr` layout corrupts errno handling for the whole syscall layer.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
