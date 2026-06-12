# Research: sources/musl/src/ldso/dl_iterate_phdr.c

## Purpose

Implements dynamic-linker public/helper entry point `static_dl_iterate_phdr` for symbol lookup, handle management, error reporting, or program-header iteration.

## Important APIs/Data Structures

Functions and aliases: `static_dl_iterate_phdr`, `weak_alias(static_dl_iterate_phdr -> dl_iterate_phdr)`.

Data structures: `struct dl_phdr_info`.

Macros/constants: `AUX_CNT`.

## Control Flow

The iterator acquires dynamic-linker state, walks loaded objects/program headers, invokes the user callback for each object, and stops when the callback returns nonzero.

## Dependencies

Direct includes: `<elf.h>`, `<link.h>`, `"pthread_impl.h"`, `"libc.h"`.

Subsystem dependency: dynamic linker internals (`dynlink.h`, ELF/linker ABI, or architecture calling convention).

## Integration Points

Integrated with musl's dynamic loader: public `dl*` functions, weak static-link stubs, architecture trampolines, and `dynlink.h` hooks cooperate so static and dynamic builds expose the same API surface.

## Risks

Dynamic-linker risk: loader locks, weak stubs, error buffering, and symbol lookup semantics are observable by applications and debuggers.

## Test/Build Signals

Build signal: link static and dynamic libc variants to confirm weak aliases and hidden dynlink hooks resolve. Runtime signal: loader tests for `dlopen`/`dlsym`/`dlerror`/`dl_iterate_phdr`, including invalid handles and missing symbols.
