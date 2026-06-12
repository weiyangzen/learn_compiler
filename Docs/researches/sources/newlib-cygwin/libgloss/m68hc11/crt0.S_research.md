# Research: sources/newlib-cygwin/libgloss/m68hc11/crt0.S

## Purpose

Provides the M68HC11/M68HC12 startup entry used before libc is available. It establishes the initial stack, calls a board/application pre-main hook, enters `main`, and loops through `exit` if termination returns.

## Important APIs and Data Structures

Exports `_start` from `.install0` and references linker symbols `_stack`, `__map_data_section`, and `__init_bss_section`. Calls `__premain`, `main`, and `exit`. The `.install0`, `.install2`, and `.install4` sections are intentionally ordered by the linker script.

## Control Flow

Execution starts in `.install0`, loads `sp` from `_stack`, continues through `.install2` to invoke `__premain`, then reaches `.install4` and calls `main`. The `fatal` label calls `exit` repeatedly so an unexpected return does not fall into arbitrary memory.

## Dependencies

Depends on the M68HC11 assembler section model, linker-provided `_stack`, and runtime objects that define `main`, `exit`, and optionally override `__premain`. Data/BSS initialization is forced by referencing the mapping and BSS symbols.

## Integration Points

This is the first code linked into bare-metal M68HC11/M68HC12 images. It integrates with linker scripts that concatenate `.install*` sections and with `syscalls.c`/serial I/O once `main` starts using libc.

## Risks

Startup has only a short hardware window before normal initialization, so adding code before stack setup is risky. Missing `_stack` or a mismatched linker script breaks boot. `main` is called without explicit argc/argv setup.

## Test and Build Signals

Build success requires assembly into the target crt object and resolution of `_stack`, `__premain`, `main`, and `exit`. Runtime signals are a valid stack at `main`, `__premain` being called once, and predictable looping if `exit` returns.
