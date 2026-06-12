# Research: sources/newlib-cygwin/winsup/cygwin/fork.cc

## Purpose
Implements Cygwin `fork`, `_Fork`, `vfork`, and the fork helper used by `posix_spawn` on top of Windows `CreateProcessW`. It creates a child process, synchronizes parent/child phases, copies stack/data state, fixes handles and DLL state, and reports POSIX-like fork results.

## Important APIs/Data Structures
`frok` carries per-fork state, including `child_info_fork ch`, child pid/handle, error text, and whether dynamically loaded DLL state must be copied. `child_info::prefork` sets up process tracking pipes. Externally visible APIs are `fork`, `_Fork`, `vfork`, `__posix_spawn_fork`, and `child_copy`.

## Control Flow
`dofork` holds global process state, sorts DLLs, captures the stack pointer, and uses `setjmp` so the copied child returns through the child path. The parent path prepares creation flags, handles scheduling and job breakaway, creates a `forker_finished` event, locks malloc/cygheap, starts the child with inherited startup data, waits for readiness, records pinfo, copies stack and DLL data/bss with `WriteProcessMemory`, waits for child DLL fixups, attaches the child, then releases it. The child path waits for parent memory setup, reinitializes TLS and user/security state, fixes shared memory and fd tables, loads DLLs after fork, applies hooks and preload handling, and returns zero.

## Dependencies
This file depends on Cygwin process tables, `child_info_fork`, `cygheap`, fd table fixups, DLL tracking, TLS, rlimits, signal/process hold logic, malloc locking, Windows process/event APIs, and NT TEB stack metadata. It also calls forkable DLL support through `dlls.setup_forkables` and `dlls.release_forkables`.

## Integration Points
`fork` and `_Fork` are libc-visible process APIs; `_Fork` intentionally skips pthread atfork handlers according to the POSIX.1-2024 comment. `__posix_spawn_fork` returns the child process handle for newlib posix_spawn synchronization. `child_copy` is a shared primitive for copying parent memory ranges into the child.

## Risks
Fork correctness depends on strict ordering: shared memory before fd fixup, malloc/cygheap locks around process creation, and no malloc while the malloc lock is held. Timeouts, retry handling, and silent failure with forkables are delicate. Stack layout, DLL relocation, impersonation, and inherited handles can regress in ways that only appear under loaded DLLs, sockets, SYSV shared memory, or non-default scheduling policies.

## Test/Build Signals
High-value tests run `fork`, `_Fork`, `vfork`, and `posix_spawn` with dynamic DLLs, sockets, shared memory, pthread atfork handlers, `SCHED_RESET_ON_FORK`, impersonation, LD_PRELOAD, and failures that trigger the second forkable retry. Build signals include architecture-specific stack pointer assembly for x86_64 and aarch64.
