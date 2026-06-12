# Research: sources/newlib-cygwin/libgloss/v850/crt0.S

## Purpose

This is the V850 reset/startup assembly. It initializes registers, clears BSS, calls C++ constructors through `___main`, calls `_main`, and exits with the returned status.

## Important APIs/Data Structures

- Exported symbol: `_start`.
- Initializes `sp`, `ep`, `gp`, and `ctbp`; V850E2V3/E3V5 also enables the FPU and initializes `fpsr`.
- Clears BSS between `_edata` and `_end`.
- Defines `_stack` in `.stack` and weak `___dso_handle` in `.data`.

## Control Flow

At `_start`, the code sets core registers using either `hilo()` or `hi/lo` sequences depending on architecture macros. It clears `.bss`, calls `___main`, reserves a small stack area, passes zeroed argc/argv/envp registers to `_main`, then calls `_exit` with `_main`'s return value.

## Dependencies

It depends on linker symbols `_stack`, `_edata`, `_end`, `__ep`, `__gp`, and `__ctbp`, plus C runtime symbols `___main`, `_main`, and `_exit`.

## Integration Points

`Makefile.inc` installs this as `crt0.o`; it is the first code executed for V850 libgloss programs.

## Risks

The file assumes data sections are loaded in place and explicitly marks ROM-to-RAM data copying as missing. BSS clear width differs across architecture branches, so section alignment matters.

## Test/Build Signals

Build signals include successful assembly for base V850 and V850E variants. Runtime signals are zeroed BSS, invoked constructors, valid stack/global pointer setup, and `_exit` receiving the exact return from `_main`.
