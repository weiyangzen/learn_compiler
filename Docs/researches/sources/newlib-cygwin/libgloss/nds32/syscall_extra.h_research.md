# Research: sources/newlib-cygwin/libgloss/nds32/syscall_extra.h

## Purpose
This NDS32 header adds target-specific syscall numbers and defines the `SYS_WRAPPER` macro for normal-mode syscall stubs.

## Important APIs/Data Structures
Macros/constants: `_SYSCALL_EXTRA_H`, `SYS_rename`, `SYS_isatty`, `SYS_system`, `SYS_geterr`, `SYS_getcmdline`. Declared data/functions: none visible in this file.

## Control Flow
`SYS_WRAPPER name,num` emits a function that executes `syscall num` and jumps to `__syscall_error_handler`.

## Dependencies
It depends on NDS32 assembler syntax and the shared error handler object.

## Integration Points
Most non-virtual-hosting NDS32 syscall assembly files include it to generate their bodies.

## Risks
The macro hard-codes the error path, so changing the handler ABI affects every generated wrapper.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
