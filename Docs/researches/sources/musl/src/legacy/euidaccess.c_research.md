# Research: sources/musl/src/legacy/euidaccess.c

## Purpose

Implements the legacy compatibility API `euidaccess` using current libc primitives or Linux syscalls so older BSD/GNU interfaces remain available.

## Important APIs/Data Structures

Functions and aliases: `euidaccess`, `weak_alias(euidaccess -> eaccess)`.

Macros/constants: `_GNU_SOURCE`.

## Control Flow

`euidaccess` adapts an obsolete public API to modern libc internals with simple validation, delegation, and errno-preserving behavior where required.

## Dependencies

Direct includes: `<unistd.h>`, `<fcntl.h>`.

## Integration Points

Integrated as source-compatible legacy libc surface. Callers see the historical function name while the implementation delegates to maintained libc/syscall primitives.

## Risks

Main risk is subtle compatibility behavior: even small wrappers can expose errno, flags, or return values that applications rely on.

## Test/Build Signals

Build signal: public legacy prototype must match the installed headers and link without conflicting aliases. Runtime signal: compatibility tests should compare return values and errno against expected historical behavior.
