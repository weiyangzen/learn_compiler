# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/crt1.S

## Purpose

This file is the MIPS ELF executable entry point that initializes ABI state and calls `__uClibc_main` with `main`, argc/argv, init/fini hooks, dynamic-loader finalizer, and stack end.

## Important APIs and Data Structures

Important symbols are `__start`, `_init`, `_fini`, `main`, `__uClibc_main`, `__data_start`, `and weak data_start. It uses MIPS GP setup macros`, `ABI pointer macros`, `and optional L_rcrt1` static PIE relocation support.

## Control Flow

At entry it sets up `$gp for PIC or non-PIC`, `handles static PIE relocation when enabled`, `loads main`, `argc`, `and argv`, `aligns the stack`, `passes _init`, `_fini`, `rtld_fini`, `and stack_end according to O32 versus N32/N64 calling conventions`, `calls __uClibc_main`, and loops if that ever returns.

## Dependencies

It depends on `<sys/regdef.h>`, `<sys/asm.h>`, `<features.h>`, the MIPS ELF ABI process-entry contract, and uClibc startup code.

## Integration Points

The linker uses this as crt startup for MIPS executables. It bridges kernel/dynamic-linker entry state to libc initialization and the application `main` function.

## Risks

GP setup, stack alignment, and ABI-specific argument placement are high risk. Static PIE relocation code must run before normal function calls because unresolved addresses require manual `$t9` setup.

## Test/Build Signals

Build signals are crt object creation and successful executable links for PIC/non-PIC and static PIE variants. Runtime signals are programs reaching `main`, correct `argc/argv`, working constructors/destructors, and no return from `__uClibc_main`.
