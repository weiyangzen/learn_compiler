# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/crt1.S

## Purpose

Xtensa ELF process entry file that defines `_start` and prepares arguments for `__uClibc_main`.

## Important APIs/Data Structures

Exports `_start`, `__data_start`, and weak `data_start`. Handles non-FDPIC, FDPIC, static PIE (`L_rcrt1`), `_init`, `_fini`, `main`, `reloc_static_pie`, `__self_reloc`, and `__uClibc_main`.

## Control Flow

At process entry it reads argc/argv from the initial stack, sets up pointers to `main`, init/fini hooks, rtld fini, and stack end, optionally performs FDPIC or static PIE relocation, then calls `__uClibc_main`. If control returns it executes `ill`.

## Dependencies

Depends on `<features.h>`, linker-provided symbols, Xtensa call0/windowed ABIs, FDPIC load maps, and libc startup code.

## Integration Points

Integrated as the first user-space code in Xtensa executables and as the bridge from the kernel/dynamic linker ABI into generic uClibc startup.

## Risks

Any register-order or relocation mistake prevents process startup. The file carries separate paths for FDPIC, static PIE, call0, and windowed ABI, so partial testing can miss broken configurations.

## Test/Build Signals

Build signals are successful creation of crt objects and link of a minimal Xtensa program. Runtime signal is a trivial `main` receiving correct argc/argv/envp and running init/fini hooks.
