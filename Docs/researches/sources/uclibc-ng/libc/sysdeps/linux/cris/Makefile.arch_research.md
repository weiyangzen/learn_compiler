# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/Makefile.arch

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/Makefile.arch` is part of the CRIS sysdeps build description. It selects architecture object files, start files, and per-port build variables that let the generic uClibc Linux build include this architecture.

## Important APIs and Data Structures

The file is mostly declarative build or ABI glue; its significant API surface is the variables, targets, and preprocessor symbols consumed by neighboring sysdeps code.

## Control Flow

The makefile fragment is evaluated by the uClibc build system. Variable assignments and conditional blocks add architecture-specific objects or flags, then the parent make logic compiles those objects into libc/startup artifacts.

## Dependencies

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

It depends on parent uClibc make variables and object-list conventions rather than C-level includes.

## Integration Points

This build fragment integrates the CRIS port with the shared uClibc Linux build by selecting the objects and rules compiled for that architecture.

## Risks

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

Build-list omissions can create link failures only for this architecture, while extra objects can duplicate generic implementations.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Run the architecture make target with verbose output and confirm the expected objects are compiled exactly once.
