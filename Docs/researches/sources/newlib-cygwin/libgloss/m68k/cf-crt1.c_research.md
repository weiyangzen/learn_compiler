# Research: sources/newlib-cygwin/libgloss/m68k/cf-crt1.c

## Purpose

Implements the C-level ColdFire runtime startup after the assembly stub: hardware hook, memory initialization, heap limit setup, constructors, `main`, and shutdown.

## Important APIs and Data Structures

Exports `__start1(void *)` and weak `hardware_init_hook`. Uses `__interrupt_vector`, `__reset`, `__data_load`, `__data_start`, `__bss_start`, `__end`, global `__heap_limit`, weak `software_init_hook`, `_init`, `_fini`, `main`, `atexit`, `memcpy`, and `memset`.

## Control Flow

It optionally calls `hardware_init_hook`, copies data if load/run addresses differ, clears BSS, records heap limit, calls `software_init_hook`, runs `_init`, registers `_fini`, calls `main(0,NULL,NULL)`, exits with the result, and resets forever if exit returns. The default hardware hook sets VBR and enables caches on supported families.

## Dependencies

Depends on linker script symbols, libc memory functions, interrupt vector table from `cf-isv.S`, and target support for `movec` to `vbr`/`cacr` where enabled.

## Integration Points

Paired with `cf-crt0.S`, `cf-isv.S`, `cf-isrs.c`, and `cf-sbrk.c` in `libcf.a`/crt objects.

## Risks

Memory section boundaries must be aligned and correct. Cache enabling is family-gated but still hardware-sensitive. Hook functions run before constructors, so they must not rely on fully initialized high-level runtime state.

## Test and Build Signals

Signals include initialized `.data`/`.bss`, VBR pointing at `__interrupt_vector`, constructors running, `main` receiving null args, and `sbrk` seeing the heap limit.
