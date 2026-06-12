# Research: sources/musl/src/ldso/__dlsym.c

## Purpose

Implements dynamic-linker public/helper entry point `stub_dlsym` for symbol lookup, handle management, error reporting, or program-header iteration.

## Important APIs/Data Structures

Functions and aliases: `stub_dlsym`, `weak_alias(stub_dlsym -> __dlsym)`, `weak_alias(stub_dlsym -> __dlsym_redir_time64)`.

## Control Flow

`stub_dlsym` is a small dynamic-linker shim: it validates arguments or forwards to hidden dynlink hooks, then exposes the result through the public libc ABI.

## Dependencies

Direct includes: `<dlfcn.h>`, `"dynlink.h"`.

Subsystem dependency: dynamic linker internals (`dynlink.h`, ELF/linker ABI, or architecture calling convention).

## Integration Points

Integrated with musl's dynamic loader: public `dl*` functions, weak static-link stubs, architecture trampolines, and `dynlink.h` hooks cooperate so static and dynamic builds expose the same API surface.

## Risks

Dynamic-linker risk: loader locks, weak stubs, error buffering, and symbol lookup semantics are observable by applications and debuggers.

## Test/Build Signals

Build signal: link static and dynamic libc variants to confirm weak aliases and hidden dynlink hooks resolve. Runtime signal: loader tests for `dlopen`/`dlsym`/`dlerror`/`dl_iterate_phdr`, including invalid handles and missing symbols. Specific signal: include 32-bit/time64 build coverage.
