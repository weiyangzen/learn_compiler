# Research: sources/uclibc-ng/ldso/ldso/dl-symbols.c

## Purpose
Defines the global linked-list head for modules loaded into the dynamic linker.

## Important APIs/Data Structures
Exports `struct elf_resolve *_dl_loaded_modules = NULL`.

## Control Flow
No runtime control flow is present. Other loader code mutates this global as modules are added.

## Dependencies
Includes `<ldso.h>` for `struct elf_resolve`.

## Integration Points
Used by symbol lookup, init/fini array execution, TLS setup, FDPIC descriptor lookup, DSBT setup, and library loading.

## Risks
Because this is shared state between ld.so and static libc contexts, initialization and mutation order matter. A stale or corrupted list head affects nearly all dynamic linker operations.

## Test/Build Signals
Build signal is a single definition with no duplicate symbol. Runtime signal is a populated module list after startup and consistent traversal by lookup/init/TLS paths.
