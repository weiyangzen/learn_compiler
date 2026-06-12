# Research: sources/valgrind/coregrind/m_initimg/initimg-linux.c

## Purpose

`initimg-linux.c` creates the initial client process image for Linux targets. It loads the client ELF, builds a Valgrind-aware environment, constructs the initial Linux stack and auxiliary vector, creates the initial brk/data segment, and initializes thread 1's guest register state for many supported Linux architectures.

## Important APIs/data structures

- `load_client(ExeInfo *info, Addr *client_ip, Addr *client_toc)` resolves the executable, calls `VG_(do_exec)`, captures entry/TOC values, and initializes `VG_(brk_base)`/`VG_(brk_limit)`.
- `setup_client_env(origenv, toolname, use_stack_cache_tunable)` injects `LD_PRELOAD` for `vgpreload_core` and optional tool preload objects, strips `VALGRIND_LAUNCHER`, and can zero `glibc.pthread.stack_cache_size`.
- `need_stack_cache_tunable(argv)` detects `--sim-hints=no-nptl-pthread-stackcache`.
- `struct auxv` models Linux auxiliary vector entries while building the client stack.
- `find_auxv(init_sp)` locates the original auxv after initial `argc`, `argv`, and `envp`, with PPC `AT_IGNOREPPC` handling.
- `setup_client_stack(init_sp, orig_envp, info, client_auxv, clstack_end, clstack_max_size, vex_archinfo)` builds argument, environment, string table, and rewritten auxv data.
- `setup_client_dataseg(max_size)` reserves and maps the initial brk segment.
- `VG_(ii_create_image)(iicii, vex_archinfo)` and `VG_(ii_finalise_image)(iifii)` are the common init-image entry points.

## Control flow

`ii_create_image` validates the executable, zeroes `ExeInfo`, loads the client, prepares the environment, chooses a stack size from the stack rlimit with 1 MiB minimum and 16 MiB default cap, and invokes `setup_client_stack`. Stack setup scans arguments, environment, and the original auxv to compute sizes, maps the client stack, copies strings, records `VG_(client_auxv)`, and copies or rewrites auxv entries. Program header, base, entry, platform strings, random bytes, exec filename, HWCAP/HWCAP2, secure mode, vDSO, and architecture-specific cache/capability entries are handled explicitly.

After stack setup, image creation reserves the brk area using the data rlimit with a default 1 MiB to 8 MiB range. `ii_finalise_image` then selects an architecture branch, initializes the matching LibVEX guest state, clears shadow states, writes initial SP/IP/TOC or ABI registers, sets segment registers or FPU/control defaults where needed, and notifies tools about defined startup registers.

## Dependencies

The file is compiled only under `VGO_linux`. It depends on Valgrind core services for ELF loading, address-space management, path lookup, rlimits/options, client state, xarrays, malloc/free, libc helpers, syscall constants, VEX architecture info, tool tracking, and thread architecture state. It also includes `<elf.h>` for Linux `AT_*` constants while defining compatibility constants if missing.

## Integration points

The public integration is through `VG_(ii_create_image)` and `VG_(ii_finalise_image)` declared by `pub_core_initimg.h`. The file feeds `VG_(client_auxv)`, `VG_(client_argc)`, `VG_(client_argv)`, `VG_(client_envp)`, `VG_(brk_base)`, `VG_(brk_limit)`, and client stack bounds used later by the scheduler, syswrap, stack handling, and tools. It also integrates Valgrind preload libraries into the client dynamic-loader path.

## Risks

Linux auxv rewriting is broad and architecture-sensitive. Incorrect `AT_HWCAP`/`AT_HWCAP2` masking can advertise unsupported instructions or hide valid ones; PPC, ARM, ARM64, S390, MIPS, NanoMIPS, and RISC-V each have startup quirks. vDSO and `AT_SYSINFO` entries are deliberately ignored in some cases, which must match Valgrind's syscall interception model. Environment changes can affect dynamic loader behavior. The brk segment is mapped executable for compatibility, but that is a permission tradeoff. Stack sizing and alignment bugs usually fail very early in client startup.

## Test/build signals

Build signals are successful Linux compilation across all supported `VGP_*_linux` branches and valid `#error` coverage for unknown platforms. Runtime signals include correct POSIX 127 for missing commands, functioning Valgrind preload injection, correct client `argc`/`argv`/`envp`, valid auxv values as seen by libc, startup under `--main-stacksize`, startup with `--sim-hints=no-nptl-pthread-stackcache`, architecture-specific register definedness notifications, and correct brk tracking through `VG_TRACK(new_mem_brk/die_mem_brk, ...)`.
