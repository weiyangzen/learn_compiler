# Research: sources/newlib-cygwin/libgloss/m68k/asm.h

## Purpose

Provides portable assembly macros for m68k libgloss sources across object formats, register-prefix conventions, immediate-prefix conventions, and PIC modes.

## Important APIs and Data Structures

Defines `SYM`, `REG`, `IMM`, register aliases (`d0`-`d7`, `a0`-`a7`, `sp`, `vbr`, etc.), and PIC helpers `PICCALL`, `PICJUMP`, `PICLEA`, and `PICPEA`. The macros use compiler-defined `__USER_LABEL_PREFIX__`, `__REGISTER_PREFIX__`, `__IMMEDIATE_PREFIX__`, `__PIC__`, and `__ID_SHARED_LIBRARY__`.

## Control Flow

Assembly files include this header before declaring global symbols or touching registers. Non-PIC builds emit direct calls/jumps/loads. PIC builds use PC-relative branches and GOT-based A5-relative address loading, with special handling for ID shared libraries.

## Dependencies

Depends on the assembler accepting C-preprocessed assembly and macro directives. The included files must use `SYM`, `REG`, and `IMM` consistently for cross-format correctness.

## Integration Points

Classic startup files, monitor glue, Fido startup, ColdFire startup, and MVME assembly all use these macros to avoid duplicating ABI syntax handling.

## Risks

If compiler prefix macros are wrong or unavailable, global labels and registers may be emitted with the wrong spelling. PIC helpers assume branch ranges are short enough for the generated form.

## Test and Build Signals

Build signals are successful preprocessing/assembly across COFF/a.out/ELF-like naming modes and correct symbol names in object dumps for `_start`, `_exit`, and monitor entry points.
