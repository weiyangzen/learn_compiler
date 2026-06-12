# Research: sources/musl/src/ldso/dlerror.c

## Purpose

Implements dynamic-linker public/helper entry point `dlerror` for symbol lookup, handle management, error reporting, or program-header iteration.

## Important APIs/Data Structures

Functions and aliases: `dlerror`, `__dl_thread_cleanup`, `__dl_vseterr`, `__dl_seterr`, `stub_invalid_handle`, `weak_alias(stub_invalid_handle -> __dl_invalid_handle)`.

Macros/constants: `malloc`, `calloc`, `realloc`, `free`.

## Control Flow

`dlerror` checks the per-thread error flag, returns and clears the stored buffer, while `__dl_vseterr` drains deferred free buffers, formats a new message, and records allocation failure with a sentinel.

## Dependencies

Direct includes: `<dlfcn.h>`, `<stdlib.h>`, `<stdarg.h>`, `"pthread_impl.h"`, `"dynlink.h"`, `"atomic.h"`.

Subsystem dependency: dynamic linker internals (`dynlink.h`, ELF/linker ABI, or architecture calling convention).

## Integration Points

Integrated with musl's dynamic loader: public `dl*` functions, weak static-link stubs, architecture trampolines, and `dynlink.h` hooks cooperate so static and dynamic builds expose the same API surface.

## Risks

Dynamic-linker risk: loader locks, weak stubs, error buffering, and symbol lookup semantics are observable by applications and debuggers. Allocation failures must leave public APIs in their documented fallback/error state.

## Test/Build Signals

Build signal: link static and dynamic libc variants to confirm weak aliases and hidden dynlink hooks resolve. Runtime signal: loader tests for `dlopen`/`dlsym`/`dlerror`/`dl_iterate_phdr`, including invalid handles and missing symbols.
