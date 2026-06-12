# Research: sources/valgrind/coregrind/m_libcproc.c

## Purpose

`m_libcproc.c` supplies process, environment, identity, resource-limit, timing, fork/spawn, and cache-maintenance services for Valgrind core without relying on libc. It also strips Valgrind-specific environment state before launching children.

## Important APIs and Data Structures

- Globals `VG_(client_envp)`, `VG_(libdir)`, and `VG_(LD_PRELOAD_var_name)` describe the client environment and platform preload variable.
- Environment APIs include `VG_(getenv)`, `VG_(env_unsetenv)`, `VG_(env_setenv)`, `VG_(env_clone)`, and `VG_(env_remove_valgrind_env_stuff)`.
- Client command helpers `VG_(client_fname)` and `VG_(client_cmd_and_args)` derive display names from `VG_(cl_exec_fd)` and argument arrays.
- Process wrappers include `VG_(waitpid)`, `VG_(execv)`, `VG_(spawn)`, `VG_(system)`, `VG_(fork)`, `VG_(ptrace)`, `VG_(sysctl)`, `VG_(prctl)`, pid/group/user getters, and resource-limit wrappers.
- Timing and CPU accounting APIs include `VG_(read_millisecond_timer)`, `VG_(clock_gettime)`, `VG_(gettimeofday)`, and `VG_(get_user_milliseconds)`.
- Atfork support stores up to `VG_MAX_ATFORK` triplets in `struct atfork` and exposes `VG_(atfork)`, `VG_(do_atfork_pre)`, `VG_(do_atfork_parent)`, and `VG_(do_atfork_child)`.
- Cache helpers `VG_(invalidate_icache)` and `VG_(flush_dcache)` implement architecture-specific instruction/data cache synchronization.

## Control Flow

Environment cleanup scans `LD_PRELOAD`, `LD_LIBRARY_PATH`, and `DYLD_INSERT_LIBRARIES`, duplicates strings when needed, removes Valgrind preload/library path entries with wildcard matching, and unsets launcher/shared-region variables. `VG_(spawn)` uses Solaris `spawn` when configured; otherwise it forks, execs with a cleaned environment, and exits the child if exec fails.

`VG_(fork)` creates a pipe and calls `register_sigchld_ignore` so Valgrind can recognize internal child `SIGCHLD` delivery. Darwin and Solaris handle split fork return values through `SysRes` high/low result words. Timing code uses monotonic clock where possible, falling back to `gettimeofday`; Darwin has version-specific handling for older `gettimeofday` return conventions.

## Dependencies

The module depends on core machine metadata, vki types and syscall numbers, file wrappers, print wrappers, signal wrappers, sequence matching, allocation, signal bookkeeping, syscall execution, xarrays for argument storage, client state, and debug logging. Darwin includes Mach headers for thread identity.

## Integration Points

This file feeds startup display, child process launching, tool helper commands, internal fork handling, signal suppression, and architecture backends that need cache coherency after generated-code writes. `m_libcprint.c` uses pid and timer APIs; `m_libcfile.c` uses identity APIs for executable checks and temporary-file naming.

## Risks

Process syscalls are highly platform-sensitive, especially Solaris wait status synthesis, Darwin fork return conventions, and 32-bit/64-bit FreeBSD detection. Environment mutation can operate on client-address strings just before exec, so string ownership and read-only duplication must stay correct. Cache maintenance uses inline assembly and kernel syscalls that must match the active architecture's ABI exactly.

## Test and Build Signals

Signals include passing fork/exec/spawn tests, no leaked Valgrind preload variables in children, correct `system()` behavior with temporary `SIGCHLD` handling, stable elapsed-time prefixes, and successful JIT/code-cache execution on architectures requiring explicit icache invalidation. Cross-platform builds are especially important for Darwin, Solaris, FreeBSD, arm64, PPC, MIPS, nanoMIPS, and RISC-V conditionals.
