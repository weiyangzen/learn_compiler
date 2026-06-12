# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/dlfcn.h

## Purpose

This header supplies mips-specific or Linux-compatible constants for `dlfcn.h` in the uClibc public bits layer.

## Important APIs and Data Structures

Macros: `RTLD_LAZY`, `RTLD_NOW`, `RTLD_BINDING_MASK`, `RTLD_NOLOAD`, `RTLD_DEEPBIND`, `RTLD_GLOBAL`, `RTLD_LOCAL`, `RTLD_NODELETE`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no executable flow. Feature macros select which constants are visible, and some headers delegate common Linux definitions to shared bits headers.

## Dependencies

It depends on Linux UAPI numeric values, uClibc feature-test macros, and public include ordering that prevents direct bits-header use where required.

## Integration Points

It integrates public libc headers with mips kernel ABI constants for the corresponding system interface.

## Risks

Wrong constants cause syscalls to receive incorrect flags or event masks. Direct inclusion guards must preserve the intended public-header layering.

## Test/Build Signals

Build signals are compile tests including the public wrapper header. Runtime signals are syscall smoke tests using representative constants from this file.
