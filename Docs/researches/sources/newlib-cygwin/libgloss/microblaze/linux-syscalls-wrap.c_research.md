# Research: sources/newlib-cygwin/libgloss/microblaze/linux-syscalls-wrap.c

## Purpose
Small C wrapper layer for MicroBlaze Linux syscall integration.

## Important APIs/Data Structures
Provides wrapper aliases between newlib low-level names and Linux syscall veneer names.

## Control Flow
Delegates calls directly to the assembly syscall functions.

## Dependencies
Depends on `linux-syscalls.S` exported symbols and newlib naming conventions.

## Integration Points
Allows libc to call `_write`/similar hooks while the assembly layer exposes Linux syscall names.

## Risks
Name mismatches cause unresolved symbols or recursion. Thin wrappers do not alter errno handling.

## Test/Build Signals
Linux-target links should resolve low-level syscall hooks through this file.
