# Research: sources/musl/src/ldso/tlsdesc.c

## Purpose

Provides C fallback TLSDESC resolver entry points for architectures whose dynamic linker ABI can bind TLS descriptors without custom assembly.

## Important APIs/Data Structures

Functions and aliases: `__tlsdesc_static`, `weak_alias(__tlsdesc_static -> __tlsdesc_dynamic)`.

## Control Flow

`__tlsdesc_static` is a small dynamic-linker shim: it validates arguments or forwards to hidden dynlink hooks, then exposes the result through the public libc ABI.

## Dependencies

Direct includes: `<stddef.h>`, `<dynlink.h>`.

Subsystem dependency: dynamic linker internals (`dynlink.h`, ELF/linker ABI, or architecture calling convention).

## Integration Points

Integrated with musl's dynamic loader: public `dl*` functions, weak static-link stubs, architecture trampolines, and `dynlink.h` hooks cooperate so static and dynamic builds expose the same API surface.

## Risks

Dynamic-linker risk: loader locks, weak stubs, error buffering, and symbol lookup semantics are observable by applications and debuggers.

## Test/Build Signals

Build signal: link static and dynamic libc variants to confirm weak aliases and hidden dynlink hooks resolve. Runtime signal: loader tests for `dlopen`/`dlsym`/`dlerror`/`dl_iterate_phdr`, including invalid handles and missing symbols.
