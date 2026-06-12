# Research: sources/uclibc-ng/ldso/ldso/ldso.c

## Purpose
Implements the main uClibc-ng dynamic loader control path. It bootstraps the loader, parses the initial process state, loads dependencies and preloads, builds symbol scopes, performs relocations, initializes TLS and debugging state, runs constructors, and transfers control to the program.

## Important APIs and Data Structures
Major functions include `_dl_debug_state`, `_dl_getenv`, `_dl_unsetenv`, `_dl_malloc`, `_dl_free`, `_dl_memalign`, `_dl_fini`, `trace_objects`, `add_ldso`, `_dl_build_local_scope`, `_dl_setup_progname`, `and _dl_get_ready_to_run. Important globals include _dl_library_path`, `_dl_preload`, `_dl_errno`, `_dl_secure`, `_dl_debug*`, `_dl_skip_args`, `_dl_malloc_function`, `_dl_free_function`, `init_fini_list`, `and scope_elem_list. The core data structures are struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, `struct link_map`, `ElfW(Dyn)`, program headers, and the auxiliary vector.

## Control Flow
The file includes startup, symbols, arrays, TLS, hash, ELF loading, and architecture interpreter code. `_dl_get_ready_to_run is the central function: it receives the loader object and load address`, `finds argc`, `argv`, `envp`, `and auxv`, `handles secure-execution environment filtering`, `processes standalone loader options`, `creates the application elf_resolve`, `parses dynamic information`, `loads DT_NEEDED libraries and preloads`, `builds init/fini order and symbol scopes`, `traces objects when requested`, `performs relocations and architecture-specific GOT relocation hooks`, `initializes TLS`, `protects RELRO`, `calls preinit/init arrays`, `resolves allocator hooks`, `and returns the user entry address. _dl_fini` later walks the finalization list in reverse and runs destructors.

## Dependencies
Depends heavily on included loader implementation units: `dl-startup.c`, `dl-symbols.c`, `dl-array.c`, `dl-debug.c`, `dl-tls.c`, `architecture LDSO_ELFINTERP`, `dl-hash.c`, `and dl-elf.c. It also uses syscall wrappers`, `environment accessors`, `dynamic table parsing`, `ELF loading`, `cache mapping`, `relocation fixup`, `TLS allocation`, `and architecture macros such as DL_RELOC_ADDR`.

## Integration Points
This is the integration hub between startup assembly, ELF parsing, dependency loading, relocation interpreters, TLS setup, `r_debug debugger notifications`, `ldd`-style tracing, prelink validation, RELRO protection, and application handoff. Architecture files in this work item plug in through included startup/sysdep/elfinterp definitions.

## Risks
Security-sensitive environment handling must preserve setuid restrictions. Loader memory allocation happens before libc allocator hooks are available. Ordering bugs in dependency scopes, init/fini lists, TLS setup, or RELRO protection can cause hard-to-debug startup failures. Architecture-specific relocation hooks can make otherwise generic changes target-dependent.

## Test and Build Signals
Strong signals are successful dynamic startup for a normal executable, PIE executable, preloaded library, secure-execution case, TLS-using program, `LD_TRACE_LOADED_OBJECTS`, and `LD_DEBUG` paths. Build signals include compiling this file once per supported architecture because it includes architecture-specific startup and relocation code.
