# Research: sources/newlib-cygwin/libgloss/m68k/fido-crt0.S

## Purpose

Provides full Fido board startup for ROM, RAM, and RedBoot execution modes, including memory-controller setup, optional memory test, vector-table setup, BSS clearing, constructors, and `main` entry.

## Important APIs and Data Structures

Exports `_start`, `environ`, `_vector_table`, and weak secondary vector tables. Uses `fido.h` register macros, mode defines `FIDO_rom`, `FIDO_ram`, `FIDO_redboot`, linker symbols `__stack`, `__bss_start`, `_end`, ROM data symbols, and handlers named `_...Handler`.

## Control Flow

Startup may program the memory offset register, chip selects, peripheral power, SRAM tests, SDRAM controller, and ROM-to-RAM data copy. It sets stack, vector base registers for contexts, clears BSS, registers destructors/fini, calls `_init`, invokes `main(0, argv-null, environ)`, then calls `exit`. Non-RedBoot builds emit a 256-entry vector table.

## Dependencies

Depends on Fido hardware register layout from `fido.h`, linker scripts selecting ROM/RAM/RedBoot mode, handler objects generated from `fido-handler.c`, and `asm.h` symbol/prefix macros.

## Integration Points

Built into `fido-rom-crt0.o`, `fido-ram-crt0.o`, and `fido-redboot-crt0.o` by `Makefile.in`; pairs with `libfido.a` and Fido linker scripts.

## Risks

This file is highly hardware-sensitive. Wrong memory timing constants, mode defines, or vector placement can prevent boot. Memory tests and controller writes must match the actual board design.

## Test and Build Signals

Signals include successful mode-specific crt builds, BSS cleared, vector tables linking all handler symbols, SDRAM/data initialized in ROM mode, and `main` reached on target hardware or simulator.
