# Research: sources/valgrind/coregrind/m_initimg/initimg-freebsd.c

## Purpose

`initimg-freebsd.c` creates the initial client process image for FreeBSD targets. It loads the ELF client, prepares `LD_PRELOAD` entries for Valgrind preload objects, builds a FreeBSD-style initial stack and auxiliary vector, reserves the client stack and brk segment, and initializes the VEX guest state for the first thread.

## Important APIs/data structures

- `load_client(ExeInfo *info, Addr *client_ip, Addr *client_toc)` resolves and loads the client executable, then initializes `VG_(brk_base)` and `VG_(brk_limit)`.
- `setup_client_env(origenv, toolname)` copies the environment, injects Valgrind preload libraries, removes `VALGRIND_LAUNCHER`, and handles x86 `LD_32_PRELOAD`.
- `copy_str()` and `copy_bytes()` populate the client stack string table.
- `find_auxv(init_sp)` locates the original auxiliary vector after `argc`, `argv`, and `envp`.
- `setup_client_stack(init_sp, new_client_envp, info, client_auxv, clstack_end, clstack_max_size)` builds `argc`, `argv`, `envp`, and rewritten auxv entries.
- `setup_client_dataseg(max_size)` creates the initial executable read/write brk page and a shrinkable reservation.
- `VG_(ii_create_image)(iicii, vex_archinfo)` coordinates load, environment, stack, and data segment setup.
- `VG_(ii_finalise_image)(iifii)` initializes guest registers for x86, amd64, and arm64 FreeBSD builds.

## Control flow

Creation starts by validating the requested executable, zeroing `ExeInfo`, loading the binary, and constructing the modified environment. It chooses the main stack size from the client stack rlimit, clamps it to the 1 MiB to 16 MiB default window unless `--main-stacksize` overrides it, and calls `setup_client_stack`. Stack setup resolves the executable path, counts argument/environment strings, sizes copied auxv entries, maps the stack, copies strings, and rewrites auxv records such as executable path, canary, page sizes, timekeeping, user stack bounds, program headers, base, entry, and hardware capability entries. After stack setup, `ii_create_image` creates the brk segment using the data rlimit clamped to 1 MiB to 8 MiB.

Finalisation initializes the architecture-specific VEX state, clears shadow state, assigns IP and SP, and handles ABI startup arguments such as amd64 passing the original stack pointer in `RDI` and arm64 passing it in `X0`.

## Dependencies

The file is compiled only under `VGO_freebsd`. It depends on Valgrind core headers for ELF loading, path scanning, address-space management, client state, rlimits/options, libc helpers, memory allocation, syscall constants, tool tracking, and thread architecture state. It also relies on FreeBSD auxiliary vector constants exposed through `pub_core_vki.h`.

## Integration points

The common init-image interface consumes `VG_(ii_create_image)` and `VG_(ii_finalise_image)`. The module integrates with `VG_(do_exec)` and `ExeInfo`, `VG_(find_executable)`/`VG_(realpath)`, `VG_(client_auxv)`, global client argument/environment records, Valgrind preload shared objects, address-space reservations, and tool notifications for register and brk memory state.

## Risks

Auxiliary-vector rewriting is ABI-sensitive. Incorrect handling of FreeBSD entries such as canary, page sizes, timekeeping, `PS_STRINGS`, user stack bounds, or program headers can break libc startup. HWCAP masking must stay aligned with VEX-supported features, especially on arm64. Stack pointer alignment differs by architecture and is easy to regress. The brk segment is deliberately executable for compatibility, which preserves behavior but broadens permissions. Environment rewriting must avoid leaking `VALGRIND_LAUNCHER` while preserving caller variables.

## Test/build signals

Build signals are successful FreeBSD compilation for x86, amd64, and arm64 branches. Runtime signals include command-not-found returning 127, successful startup of dynamically linked clients, correct `LD_PRELOAD`/`LD_32_PRELOAD` behavior, sane `VG_(client_auxv)`, expected stack bounds under default and `--main-stacksize` settings, functioning libc startup canary/pagesize data, and first-thread guest registers matching FreeBSD ABI expectations.
