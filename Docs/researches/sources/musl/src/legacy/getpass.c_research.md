# Research: sources/musl/src/legacy/getpass.c

## Purpose

Implements the legacy compatibility API `getpass` using current libc primitives or Linux syscalls so older BSD/GNU interfaces remain available.

## Important APIs/Data Structures

Functions and aliases: `getpass`.

Data structures: `struct termios`.

Macros/constants: `_GNU_SOURCE`.

## Control Flow

`getpass` adapts an obsolete public API to modern libc internals with simple validation, delegation, and errno-preserving behavior where required.

## Dependencies

Direct includes: `<stdio.h>`, `<termios.h>`, `<unistd.h>`, `<fcntl.h>`, `<string.h>`.

## Integration Points

Integrated as source-compatible legacy libc surface. Callers see the historical function name while the implementation delegates to maintained libc/syscall primitives.

## Risks

Main risk is subtle compatibility behavior: even small wrappers can expose errno, flags, or return values that applications rely on.

## Test/Build Signals

Build signal: public legacy prototype must match the installed headers and link without conflicting aliases. Runtime signal: compatibility tests should compare return values and errno against expected historical behavior.
