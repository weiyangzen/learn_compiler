# Research: sources/newlib-cygwin/libgloss/m68k/crt0.S

## Purpose

Provides classic m68k startup for monitor-loaded bare-metal programs.

## Important APIs and Data Structures

Exports `_start` and weak `start`, defines an empty `environ`, references `main`, `exit`, hooks, `atexit`, `__INIT_SECTION__`, `__FINI_SECTION__`, `__stack`, `__bss_start`, and `_end`.

## Control Flow

It optionally sets `sp` from `__stack`, creates a frame, clears BSS, calls hardware/software hooks when present, registers destructors/fini, runs init code, calls `main(0, &NULL, environ)`, then passes the return value to `exit`.

## Dependencies

Depends on `asm.h`, linker symbols, C runtime init/fini sections, and optional board hooks.

## Integration Points

Used by classic m68k BSPs such as BCC, IDP, and MVME libraries selected by `Makefile.in`.

## Risks

BSS clearing is hand-written and CPU-family conditional. Hook detection uses address comparisons that depend on symbol resolution semantics. No argv content is provided.

## Test and Build Signals

Signals include cleared BSS, hooks firing if supplied, constructors/destructors running, and `main` returning through libc `exit`.
