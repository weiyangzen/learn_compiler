# Research: sources/valgrind/coregrind/m_syswrap/syswrap-generic.c

## Purpose

`syswrap-generic.c` implements Valgrind's generic Unix syscall wrapper support for Linux, Darwin, Solaris, and FreeBSD builds. It provides reusable helper routines and `PRE(sys_*)` / `POST(sys_*)` wrappers that validate client syscall arguments, describe client memory accesses to tools, emulate or redirect selected kernel-visible behavior, and keep Valgrind's address-space, debug-info, thread, signal, and file-descriptor state synchronized with successful syscalls.

The file is not a standalone syscall table. Architecture and OS-specific wrappers normalize arguments elsewhere, then call these generic helpers or bind these generic `PRE`/`POST` handlers through Valgrind's syscall wrapping machinery.

## Important APIs/Data Structures

Key exported `ML_`/`VG_` entry points:

- `ML_(guess_and_register_stack)` finds the client memory segment containing a new thread stack pointer, records stack bounds in `ThreadState`, and registers the stack with the core stack tracker.
- `ML_(valid_client_addr)` checks whether a range is client-owned, free, or reserved before syscalls can change it; it emits user warnings and optional backtraces for suspicious ranges.
- `ML_(client_signal_OK)` validates client signal numbers against Valgrind's supported signal range.
- `ML_(safe_to_deref)` is an internal guard for wrapper-side reads of client addresses.
- `ML_(notify_core_and_tool_of_mmap)`, `ML_(notify_core_and_tool_of_munmap)`, `ML_(notify_core_and_tool_of_mprotect)`, and Linux-only `ML_(notify_core_and_tool_of_madv_guard)` update aspacem, tool memory state, debug-info state, and translation cache state after mapping changes.
- `ML_(get_next_new_fd)`, `ML_(get_fd_count)`, `ML_(record_fd_close_range)`, `ML_(record_fd_close)`, `ML_(record_fd_open_with_given_name)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(fd_recorded)`, `ML_(find_fd_recorded_by_fd)`, and `ML_(fd_allowed)` implement file descriptor accounting and policy.
- `VG_(show_open_fds)` and `VG_(init_preopened_fds)` expose descriptor diagnostics and inherited descriptor discovery to the rest of the core.
- `ML_(pre_mem_read_sockaddr)`, `ML_(buf_and_len_pre_check)`, `ML_(buf_and_len_post_check)`, and the socket `ML_(generic_PRE/POST_sys_*)` helpers centralize socket memory annotation.
- `ML_(generic_PRE_sys_mmap)` implements the shared mmap policy: validate flags/address/offset/fd, get an aspacem advisory address, call the kernel without notification, then notify aspacem, debuginfo, and tools.
- `ML_(pre_argv_envp)`, `VG_(reap_threads)`, and `handle_pre_sys_execve` implement the common `execve`/`execveat` preparation path.
- `ML_(PRE_unknown_ioctl)` and `ML_(POST_unknown_ioctl)` provide generic fallback memory annotations for unrecognized ioctl requests.
- `ML_(do_sigkill)` handles internal SIGKILL delivery when a client targets a Valgrind-managed thread.

Important local data structures:

- `OpenFd` is a doubly linked list node for tracked descriptors. It stores `fd`, optional `pathname`, a lazily computed `description`, open and close `ExeContext` pointers, a `fd_closed` flag, and `next`/`prev` links.
- `BadCloseExtra`, `FdBadUse`, and `NotClosedExtra` are error payloads used by file-descriptor diagnostics.
- `struct vki_pmsg_strbuf` is defined locally for old Linux Streams `getpmsg`/`putpmsg` wrappers because it is not part of the normal kernel headers.
- `MapRequest` is used by `ML_(generic_PRE_sys_mmap)` to describe fixed, hinted, aligned, or unconstrained mapping requests to aspacem.
- VKI structs such as `vki_msghdr`, `vki_iovec`, `vki_sockaddr_*`, `vki_semid*_ds`, `vki_shmid*_ds`, `vki_dirent`, `vki_dirent64`, `vki_rlimit`, `vki_timespec`, and `vki_timeval` form the syscall ABI model used for memory annotations.

## Control Flow

The file starts with low-level helpers for stack registration, address validation, signal validation, and safe wrapper-side dereferencing. The mapping section then normalizes page ranges, notifies aspacem and tools, implements optional `mremap` emulation with explicit grow/shrink/move cases, and wires `mprotect`, `munmap`, `madvise` guard handling, and generic `mmap` through those notification routines.

File descriptor tracking is a separate subsystem. `VG_(init_preopened_fds)` seeds `allocated_fds` from `/proc/self/fd` where available, or by probing `fcntl(F_GETFL)`. Open wrappers call `ML_(record_fd_open_*)` after successful fd creation, close wrappers call `ML_(record_fd_close)` before the kernel close, and validation paths call `ML_(fd_allowed)` before using or creating descriptors. `VG_(show_open_fds)` converts remaining live descriptors into `FdNotClosed` reports at shutdown.

Socket wrappers share a common pattern. `PRE` helpers mark outgoing buffers as reads and incoming buffers as writes, using `ML_(pre_mem_read_sockaddr)` for address-family-specific sockaddr coverage and `ML_(buf_and_len_pre_check)` for pointer-plus-length output pairs. `POST` helpers mark kernel-written memory and record newly received descriptors from `SCM_RIGHTS` control messages.

IPC wrappers cover semaphores and shared memory. Semaphore wrappers mark `semctl` buffers based on command kind, using `get_sem_count` to size `GETALL`/`SETALL` arrays. Shared-memory wrappers query segment size, choose or validate attach addresses, notify aspacem and tools after attach, and tear down shared-memory mappings after detach.

`ML_(generic_PRE_sys_mmap)` is a central path. It rejects bad fds, zero lengths, misaligned addresses, and misaligned offsets; classifies the request as fixed, aligned, hint, or any-address; asks aspacem for an advisory client address; performs the kernel mmap with `VG_(am_do_mmap_NO_NOTIFY)`; retries hints or unconstrained hugepage-like mappings when allowed; and on success notifies aspacem, debuginfo, and the active tool.

The syscall wrapper section defines `PRE` and `POST` macros for generic wrappers. Simple wrappers mostly call `PRINT`, `PRE_REG_READn`, and `PRE_MEM_READ`/`PRE_MEM_WRITE`. More involved wrappers either emulate behavior (`sys_exit`, `sys_brk`, `sys_mremap`, `sys_sigaltstack`, parts of `sys_kill`), redirect `/proc/self` views (`sys_open`, `sys_readlink`, `getdents`/`getdents64` filtering), update Valgrind resource limits (`getrlimit`/`setrlimit`), or perform major process transition work (`sys_fork`, `sys_execve`).

The `execve` path validates argv/envp, performs pre-exec permission checks, decides whether the child should be traced under a fresh Valgrind launcher, shuts down gdbserver if needed, terminates other threads, rewrites argv/envp when tracing, restores signal dispositions and masks, then calls the real `execve`. If that final syscall fails after state mutation, the process exits because recovery is explicitly unsupported.

## Dependencies

This file depends heavily on Valgrind core headers:

- Address-space and mapping state: `pub_core_aspacemgr.h`, `pub_core_clientstate.h`, `pub_core_transtab.h`, `pub_core_debuginfo.h`.
- Thread, scheduler, stack, and signal state: `pub_core_threadstate.h`, `pub_core_scheduler.h`, `pub_core_signals.h`, `pub_core_libcsignal.h`, `pub_core_stacks.h`.
- Tool callbacks and memory tracking: `pub_core_tooliface.h` and `VG_TRACK(...)`.
- Syscall ABI and syscall results: `pub_core_vki.h`, `pub_core_vkiscnums.h`, `pub_core_syscall.h`, `pub_core_syswrap.h`.
- Diagnostics and errors: `pub_core_errormgr.h`, `pub_core_stacktrace.h`, `pub_core_debuglog.h`, `pub_core_libcprint.h`.
- Runtime utility layers: `pub_core_libcbase.h`, `pub_core_libcfile.h`, `pub_core_libcproc.h`, `pub_core_mallocfree.h`, `pub_core_xarray.h`, `pub_core_ume.h`, and `pub_core_gdbserver.h`.
- Local private contracts: `priv_types_n_macros.h` and `priv_syswrap-generic.h`.

Compilation is gated by `VGO_linux || VGO_darwin || VGO_solaris || VGO_freebsd`, with many smaller feature gates such as `HAVE_MREMAP`, `__NR_getdents`, `__NR_getdents64`, `VKI_MAP_FIXED_NOREPLACE`, `VKI_MAP_32BIT`, `VKI_AF_BLUETOOTH`, `VKI_AF_NETLINK`, and OS/architecture exclusions.

## Integration Points

The file integrates with Valgrind's syscall dispatcher through `DEFN_PRE_TEMPLATE(generic, name)` and `DEFN_POST_TEMPLATE(generic, name)`, exposed locally as `PRE(name)` and `POST(name)`. Platform-specific syscall tables can bind these handlers directly, while platform files can call the `ML_(generic_*)` helpers for normalized argument handling.

It integrates with aspacem through functions such as `VG_(am_get_advisory)`, `VG_(am_notify_client_mmap)`, `VG_(am_notify_munmap)`, `VG_(am_notify_mprotect)`, `VG_(am_do_mmap_NO_NOTIFY)`, `VG_(am_munmap_client)`, `VG_(am_relocate_nooverlap_client)`, `VG_(am_extend_map_client)`, and `VG_(am_extend_into_adjacent_reservation_client)`.

It integrates with tools via `PRE_MEM_*`, `POST_MEM_*`, direct `VG_(tdict)` callbacks, and `VG_TRACK(...)` events such as `new_mem_mmap`, `die_mem_munmap`, `change_mem_mprotect`, `copy_mem_remap`, `new_mem_brk`, and `die_mem_brk`.

It integrates with error reporting by generating `FdBadClose`, `FdNotClosed`, and `FdBadUse` records through `VG_(maybe_record_error)` / `VG_(unique_error)` and by providing printer/equality/extra-size callbacks.

It integrates with process execution and child tracing through `VG_(should_we_trace_this_child)`, `VG_(pre_exec_check)`, `VG_(name_of_launcher)`, `VG_(args_for_valgrind)`, `VG_(env_remove_valgrind_env_stuff)`, `VG_(env_setenv)`, `VG_(nuke_all_threads_except)`, `VG_(reap_threads)`, and raw `__NR_execve`.

It also integrates with Valgrind's virtualization of `/proc/self/exe`, `/proc/self/auxv`, `/proc/self/cmdline`, `/proc/self/fd`, and `/proc/self/fdinfo` so the client sees the intended executable and does not see Valgrind's reserved descriptors.

## Risks

Address-space synchronization is high risk. The mmap, mremap, brk, munmap, mprotect, shmat, and shmdt paths must keep kernel mappings, aspacem segments, tool memory state, debuginfo mappings, and translation invalidation aligned. Missing a notification can leave tools with stale addressability or executable translations.

Descriptor tracking is stateful and cross-cutting. Close is recorded in `PRE(sys_close)` because a failed close can still make a descriptor invalid, which is easy to break if moved to `POST`. `dup2`, descriptor passing through `SCM_RIGHTS`, close ranges, and inherited descriptors all interact with `fd_count` and error reporting.

Wrapper-side dereferences of client memory are guarded in many places but not uniformly by one abstraction. Several paths inspect client data after `PRE_MEM_*` annotations, so incorrect `safe_to_deref` sizing can cause false reports or unsafe wrapper reads.

The `execve` path intentionally cannot recover after certain state changes. Any added precondition must happen before thread teardown, environment rewriting, signal reset, and the raw `execve` call.

OS and architecture conditionals are dense. A change for one ABI can silently affect another through shared generic wrappers, especially around `mmap` offset units, 32-bit merged arguments, IPC multiplexing, `getdents`, `fork`, and resource-limit behavior.

The `/proc/*/fd` filtering code rewrites kernel `getdents` buffers and may refill them by issuing extra syscalls. It must preserve directory stream semantics while hiding Valgrind descriptors, and changes can affect programs that enumerate descriptors directly.

Some comments identify known approximations or limitations: Darwin cannot use `ML_(generic_PRE_sys_mmap)`, `execve` pending signal semantics are imperfect, `select` memory sizing may understate the read set, unknown sockaddr families may produce padding-related false positives, and mmap debug-info notification is asymmetric in the generic notification helper.

## Test/Build Signals

Build signals should include compiling this file under each target OS/architecture combination that selects it, with special attention to feature-gated branches: `HAVE_MREMAP`, `__NR_getdents`, `__NR_getdents64`, direct vs multiplexed SysV IPC, 32-bit vs 64-bit syscall argument layouts, and `VKI_MAP_*` variants.

Runtime test signals should cover memory-map lifecycle behavior: anonymous and file-backed `mmap`, fixed mappings, hinted mappings that need retry, hugepage-like mapping fallback, `mremap` shrink/grow/move, `munmap`, `mprotect`, `brk` grow/shrink, `shmat`, and `shmdt`. Tool-visible addressability and translation invalidation are the important outcomes.

Descriptor tests should exercise invalid fd use, double close, close of Valgrind-owned fds, `dup`/`dup2`, `socket`, `socketpair`, `accept`, `SCM_RIGHTS`, inherited descriptors, `close_range`, and shutdown open-fd reports with both plain text and XML output.

Process tests should cover `fork`, `execve`, traced child exec, untraced setuid restrictions, argv/envp validation, gdbserver shutdown around exec, and signal-mask/disposition handoff.

Filesystem and `/proc` tests should cover `open` and `readlink` of `/proc/self/exe`, `/proc/<pid>/exe`, `/proc/self/auxv`, `/proc/self/cmdline`, plus `getdents` and `getdents64` on `/proc/self/fd` and `/proc/self/fdinfo` to verify Valgrind descriptor filtering and refill behavior.

General wrapper tests should verify that `PRE_MEM_READ`, `PRE_MEM_WRITE`, and `POST_MEM_WRITE` annotations match syscall success/failure behavior for reads/writes, vector IO, socket buffers, timers, rlimits, stat/statfs, wait calls, ioctl fallback, and directory reads.
