# Research: sources/musl/ldso/dynlink.c

## Purpose
This file is musl's dynamic linker/loader core. It maps ELF DSOs, resolves dependencies and symbols, applies relocations, initializes TLS, runs constructors/destructors, and implements runtime `dlopen`/`dlsym`/`dlclose`-style behavior.

## Important APIs/Data Structures
- Implemented function definitions include: `dl_strcmp`, `laddr`, `laddr_pg`, `decode_vec`, `search_vec`, `sysv_hash`, `gnu_hash`, `sysv_lookup`, `gnu_lookup`, `gnu_lookup_filtered`, `find_sym2`, `find_sym`, `get_lfs64`, `do_relocs`, `memcpy`, `do_relr_relocs`, `redo_lazy_relocs`, `reclaim`, `reclaim_gaps`, `read_loop`, `mmap_fixed`, `unmap_library`, `map_library`, `path_open`, `fixup_rpath`, `decode_dyn`, `count_syms`, `dl_mmap`, and 36 more.
- Core structures/types referenced or declared include: `debug`, `td_index`, `dso`, `fdpic_loadmap`, `tls_module`, `funcdesc`, `symdef`, `builtin_tls`, `pthread`, `fdpic_dummy_loadmap`, `stat`, `dl_phdr_info`.
- Important macros/constants include: `_GNU_SOURCE`, `SYSCALL_NO_TLS`, `PAGE_SIZE`, `malloc`, `calloc`, `realloc`, `free`, `MAXP2(a,b)`, `ALIGN(x,y)`, `container_of(p,t,m)`, `countof(a)`, `MIN_TLS_ALIGN`, `ADDEND_LIMIT`, `strcmp(l,r)`, `fpaddr(p,`, `laddr(p,`, `laddr_pg(p,`, `OK_TYPES`, `OK_BINDS`, `ARCH_SYM_REJECT_UND(s)`.

## Control Flow
The loader builds `struct dso` records from program headers and dynamic sections, searches library paths, maps dependencies breadth-first, resolves SysV/GNU hashes and version information, applies relocation classes, protects RELRO ranges, updates TLS state, invokes constructors in dependency order, and records debugger state. Runtime calls take loader locks and use failure jump buffers to unwind partial loads.

## Dependencies
- Direct includes: `<stdlib.h>`, `<stdarg.h>`, `<stddef.h>`, `<string.h>`, `<unistd.h>`, `<stdint.h>`, `<elf.h>`, `<sys/mman.h>`, `<limits.h>`, `<fcntl.h>`, `<sys/stat.h>`, `<errno.h>`, `<link.h>`, `<setjmp.h>`, `<pthread.h>`, `<ctype.h>`, `<dlfcn.h>`, `<semaphore.h>`, `<sys/membarrier.h>`, `"pthread_impl.h"`, `"fork_impl.h"`, `"libc.h"`, `"dynlink.h"`.
- Depends on ELF definitions, syscalls, `mmap`/`mprotect`, pthread/TLS internals, libc allocation aliases, dynamic-linker private headers, and architecture relocation definitions supplied through musl internals.
- The code intentionally avoids assuming fully initialized libc during early startup; several helpers are local or aliased to internal libc implementations.

## Integration Points
- Integrates with the kernel ELF interpreter contract, the application entry stack, auxiliary vector, program headers, and dynamic section tags.
- Exposes or backs runtime dynamic-loading interfaces through `<dlfcn.h>`/`<link.h>` while also coordinating with debugger rendezvous state via `_dl_debug_addr`.
- TLS setup integrates with pthread internals and must coordinate static TLS, dynamic TLS module IDs, and thread pointer initialization.

## Risks
- Loader regressions are high impact: incorrect relocation ordering, path search, TLS layout, or RELRO protection can prevent every dynamically linked program from starting.
- Early startup has limited libc services; introducing calls that require initialized TLS, malloc, locale, or locks before setup can crash before diagnostics work.
- Security-sensitive behavior includes library search paths, setuid/setgid restrictions, RELRO, symbol interposition, and destructor ordering.

## Test/Build Signals
- Build signal: dynamic musl builds must link the loader and produce a runnable interpreter for the target architecture.
- Runtime signal: smoke tests should execute dynamic binaries, dependency trees, TLS-using DSOs, constructors/destructors, `dlopen`/`dlsym`/`dlclose`, setuid-safe path handling, and relocation-heavy libraries.
- Debug/ABI signal: gdb rendezvous, `ldd` mode, symbol version cases, and architecture-specific relocation tests should continue to work.
