# Research: sources/musl/src/legacy/utmpx.c

## Purpose

Implements the legacy compatibility API `endutxent` using current libc primitives or Linux syscalls so older BSD/GNU interfaces remain available.

## Important APIs/Data Structures

Functions and aliases: `endutxent`, `setutxent`, `getutxent`, `getutxid`, `getutxline`, `pututxline`, `updwtmpx`, `__utmpxname`, `weak_alias(endutxent -> endutent)`, `weak_alias(setutxent -> setutent)`, `weak_alias(getutxent -> getutent)`, `weak_alias(getutxid -> getutid)`, `weak_alias(getutxline -> getutline)`, `weak_alias(pututxline -> pututline)`, `weak_alias(updwtmpx -> updwtmp)`, `weak_alias(__utmpxname -> utmpname)`, `weak_alias(__utmpxname -> utmpxname)`.

Data structures: `struct utmpx`.

Macros/constants: `_GNU_SOURCE`.

## Control Flow

`endutxent` adapts an obsolete public API to modern libc internals with simple validation, delegation, and errno-preserving behavior where required.

## Dependencies

Direct includes: `<utmpx.h>`, `<stddef.h>`, `<errno.h>`.

## Integration Points

Integrated as source-compatible legacy libc surface. Callers see the historical function name while the implementation delegates to maintained libc/syscall primitives.

## Risks

Main risk is subtle compatibility behavior: even small wrappers can expose errno, flags, or return values that applications rely on.

## Test/Build Signals

Build signal: public legacy prototype must match the installed headers and link without conflicting aliases. Runtime signal: compatibility tests should compare return values and errno against expected historical behavior.
