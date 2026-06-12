# Research: sources/newlib-cygwin/libgloss/arc64/asm.h

## Purpose

`arc64/asm.h` provides assembly macros that abstract ARC64 32-bit and 64-bit code-generation differences.

## Important APIs and Data Structures

Important macros are `WORD`, `MOVRI_S`, `MOVR_S`, `MOVR`, `PUSHR`, `POPR`, `SUBR`, and `ADDPCL`. Definitions differ for `__ARC64_ARCH32__` and `__ARC64_ARCH64__`.

## Control Flow

Startup assembly includes the header and writes generic macro calls. The preprocessor selects `.word` or `.xword`, short or long moves, push/pop forms, subtraction, and PC-relative address materialization.

## Dependencies

It depends on ARC64 compiler predefined architecture-width macros.

## Integration Points

This header is used by `crt0.S`, `crti.S`, and `crtn.S` to share one source shape across ARC64 modes.

## Risks

If neither architecture-width macro is defined, preprocessing fails. Macro behavior must match assembler syntax and pointer width in each mode.

## Test and Build Signals

Build signals are successful assembly for ARC64 arch32 and arch64 toolchains. Runtime signals include correct pointer-sized argv data and stack frame operations.
