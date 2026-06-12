# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/elfmacro.h

## Purpose
- Provides assembler and C macros for symbol export, aliases, and initcall section registration in the LEON libgloss runtime.

## Important APIs/Data Structures
- Defines `FUNC_BEGIN`, `FUNC_END`, `FUNC_EXPORT`, `DATA_EXPORT`, `weak_alias`, `strong_alias`, `initcall_t`, `__define_initcall`, and `libc_initcall`.

## Control Flow
- Assembly macros mark functions and objects for ELF; C macros place initcall function pointers into `.initcall*.init` sections scanned by `initcalls.c`.

## Dependencies
- Depends on GCC attributes, ELF assembler directives, and linker-provided `__leonbare_initcall_start`/`__leonbare_initcall_end` symbols.

## Integration Points
- Used by assembly files such as `kernel_context.S` and by C modules that want startup callbacks before user code.

## Risks
- Section names and symbol typing are linker-contract details; a linker script mismatch leaves initcalls invisible or symbols untyped.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
