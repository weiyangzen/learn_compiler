# Research: sources/uclibc-ng/ldso/libdl/libdl.c

## Purpose
Implements the runtime dynamic loading API for uClibc: `dlopen`, `dlsym`, `dlclose`, `dlerror`, `and dladdr`. It embeds selected ldso support code so libdl can map objects, resolve symbols, run constructors/destructors, update TLS metadata, and report errors.

## Important APIs/Data Structures
Public APIs are `dlopen`, `dlsym`, `dlclose`, `dlerror`, `and dladdr. Important internals include do_dlopen`, `do_dlsym`, `do_dlclose`, `do_dladdr`, `_dl_build_local_scope`, `_dl_tls_symaddr`, `remove_slotinfo`, `_dl_mutex`, `struct dyn_elf`, `struct elf_resolve`, `struct link_map`, `struct r_debug`, `TLS slotinfo lists`, `_dl_symbol_tables`, `_dl_handles`, `and _dl_loaded_modules`.

## Control Flow
`dlopen` locks the recursive loader mutex, maps or finds the requested object, resolves dependencies and relocations, updates scopes/TLS/debug state, and runs init arrays. `dlsym` resolves a name in a handle-specific or global scope and handles TLS symbols specially. `dlclose` decrements use counts, runs fini arrays when needed, removes handles/scopes/TLS slotinfo, and unmaps unused objects. `dlerror` returns and clears the thread-visible loader error, while `dladdr` scans loaded modules for an address range and closest symbol.

## Dependencies
Depends on ldso headers and included implementation units selected by `Makefile.in`: array/debug/hash/ELF mapping code plus the target `LDSO_ELFINTERP`. It also depends on malloc/free hooks, loader globals, TLS support headers when enabled, recursive mutex support, and architecture resolver objects.

## Integration Points
Built as `libdl` and also folded into libc object aggregates depending on configuration. It is the user-facing API layer over the same loader state used by program startup, and it updates debugger rendezvous state through `_dl_debug_addr`.

## Risks
Loader state is global and mutation-heavy, so locking and error unwinding are critical. TLS slotinfo removal can affect running threads. Constructor/destructor order, reference counts, and symbol-scope construction must match ELF semantics or plugins can resolve against the wrong object.

## Test/Build Signals
Signals include successful shared/static libdl builds for multiple architectures, plugin load/unload tests, repeated opens of the same SONAME, `RTLD_GLOBAL`/local scope tests, TLS symbol lookup through `dlsym`, destructor execution on `dlclose`, and `dladdr` address classification.
