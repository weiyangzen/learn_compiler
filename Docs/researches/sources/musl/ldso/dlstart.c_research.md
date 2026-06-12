# Research: sources/musl/ldso/dlstart.c

## Purpose
This file is the first C-stage entry support for musl's dynamic loader. It runs before normal libc/TLS setup, decodes the initial stack and dynamic vector, applies self-relocations needed for the loader to execute, and transfers control to the later dynamic-linking stage.

## Important APIs/Data Structures
- Implemented function definitions include: `_dlstart_c`.
- Core structures/types referenced or declared include: `fdpic_loadseg`, `fdpic_loadmap`.
- Important macros/constants include: `START`, `SHARED`, `GETFUNCSYM(fp,`.

## Control Flow
Startup control begins at the architecture entry glue, locates `argc`, `argv`, `envp`, and `auxv`, decodes loader dynamic tags, computes the load base, applies relative/symbolic relocations required by the loader itself, and then calls the stage-3 dynamic linker entry with the original process metadata.

## Dependencies
- Direct includes: `<stddef.h>`, `"dynlink.h"`, `"libc.h"`, `"crt_arch.h"`.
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
