# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/crt1.S

## Purpose

This file is the MicroBlaze ELF program entry point, preparing initial process arguments and tail-calling uClibc startup.

## Important APIs and Data Structures

The main symbol is `_start. It references main`, `_init`, `_fini`, `__uClibc_main`, `__data_start`, `and weak data_start. It maps the kernel-provided stack into the seven startup arguments expected by __uClibc_main`.

## Control Flow

At process entry it loads `main into r5`, `reads argc from the stack`, `computes argv`, `supplies _init`, `_fini`, `and null rtld_fini`, `reserves ABI stack space`, `stores stack_end`, `and branches to __uClibc_main`.

## Dependencies

It depends on `<libc-symbols.h>`, the MicroBlaze ABI stack layout at entry, and uClibc's startup contract.

## Integration Points

The linker includes this in executable startup objects. It connects kernel process entry to libc initialization, constructors/destructors, and application `main`.

## Risks

Stack alignment and argument positions are fragile. A wrong `stack_end` or `_init`/`_fini` pointer breaks startup, cleanup, or environment discovery.

## Test/Build Signals

Build signals are successful creation of crt objects and final executable links. Runtime signals are trivial MicroBlaze programs reaching `main`, receiving correct `argc/argv`, and running init/fini hooks.
