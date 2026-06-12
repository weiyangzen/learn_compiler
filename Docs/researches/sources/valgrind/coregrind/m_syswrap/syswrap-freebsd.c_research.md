# Research: sources/valgrind/coregrind/m_syswrap/syswrap-freebsd.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_792ceaf511a1_0001: lines 1-7820
- chunk_a5316ff436d0_0002: lines 7821-8135

## Synthesized Findings

### chunk_792ceaf511a1_0001 lines 1-7820

# Chunk Research: chunk_792ceaf511a1_0001

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-freebsd.c`  
Line range: 1-7820

## Scope

This chunk covers the FreeBSD-specific Valgrind syscall wrapper implementation from file start through the early part of `ML_(syscall_table)`. It includes:

- FreeBSD thread startup/exit helpers, main-thread stack setup, fork support, and safe signal-mask copying.
- `PRE`/`POST` wrappers for many FreeBSD syscalls through `pdwait`.
- The beginning of the syscall dispatch table through syscall 367 comments. The dispatch table continues after this chunk, and `ML_(get_freebsd_syscall_entry)` is outside this range.

## APIs And Entry Points

Externally visible or cross-module entry points in this chunk:

- `Bool VG_(get_capability_mode)(void)`: returns the static FreeBSD capability-mode flag.
- `Word ML_(start_thread_NORETURN)(void *arg)`: starts a Valgrind-managed FreeBSD thread on its Valgrind stack.
- `Addr ML_(allocstack)(ThreadId tid)`: lazily allocates and records the Valgrind stack for a thread.
- `void VG_(main_thread_wrapper_NORETURN)(ThreadId tid)`: allocates a main-thread Valgrind stack and transfers execution to `run_a_thread_NORETURN`.
- `SysRes ML_(do_fork)(ThreadId tid)`: common fork path used by `fork` and `vfork` wrappers.
- `const SyscallTableEntry ML_(syscall_table)[]`: begins the FreeBSD syscall number to wrapper table.

Internal helpers:

- `thread_wrapper` initializes thread state, takes the BigLock, records LWP/threadgroup state, calls the scheduler, and returns the scheduler exit code.
- `run_a_thread_NORETURN` wraps full thread lifetime, stack registration/deregistration, tool exit notifications, last-thread shutdown, and architecture-specific raw `thr_exit`.
- `ML_(make_safe_mask)` / `ML_(free_safe_mask)` clone and sanitize client signal masks for blocking syscalls that temporarily install a mask.
- `do_readlink` virtualizes `/proc/<pid>/file` and `/proc/curproc/file`.
- `sysctl_kern_ps_strings`, `sysctl_kern_usrstack`, and `sysctl_kern_proc_pathname` virtualize selected `sysctl` values that must reflect Valgrind's guest view.
- `aio_init` and `aiov_init` lazily create `OSet` tables for asynchronous read tracking.

The syscall wrappers follow Valgrind's `DEFN_PRE_TEMPLATE(freebsd, name)` and `DEFN_POST_TEMPLATE(freebsd, name)` model. They use `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `POST_MEM_WRITE`, `SET_STATUS_*`, and syscall flags such as `SfMayBlock`, `SfPollAfter`, `SfPostOnFail`, `SfYieldAfter`, and `SfKernelRestart`.

## Control Flow

Thread lifecycle:

- `VG_(main_thread_wrapper_NORETURN)` calls `ML_(allocstack)`, optionally registers the Valgrind stack for inner Valgrind, then uses `ML_(call_on_new_stack_0_1)` to run `run_a_thread_NORETURN`.
- `ML_(start_thread_NORETURN)` is the non-main-thread entry and simply calls `run_a_thread_NORETURN` with the thread id from `ThreadState`.
- `run_a_thread_NORETURN` calls `thread_wrapper`, then handles termination. If this is the last living thread, it invokes `VG_(address_of_m_main_shutdown_actions_NORETURN)`. Otherwise it calls `VG_(exit_thread)`, marks the thread slot empty using architecture-specific assembly, and performs raw `thr_exit`.
- `thread_wrapper` acquires the BigLock, resets error disabling, emits `VG_TRACK(pre_thread_first_insn)`, sets FreeBSD LWP and threadgroup fields, and enters `VG_(scheduler)`.

Process creation:

- `ML_(do_fork)` blocks all signals, calls Valgrind atfork pre hooks, performs raw `__NR_fork`, then runs child or parent atfork hooks and restores the saved signal mask.
- `sys_fork` and `sys_vfork` delegate to `ML_(do_fork)` and yield after success.
- `sys_pdfork` has a similar inline fork path for process descriptors, using a file-static `pdfork_saved_mask`; it also writes/records the returned process descriptor in `POST`.

Wrapper dispatch:

- Each `PRE(sys_*)` validates register and memory inputs, may emulate the syscall by setting status directly, may rewrite arguments before entering the kernel, and sets scheduler flags.
- Each `POST(sys_*)` marks output memory as initialized, updates Valgrind fd tracking, or performs post-call bookkeeping.
- The dispatch table maps syscall numbers to wrappers via `BSDX_`, `BSDXY`, `GENX_`, and `GENXY`; architecture and FreeBSD-version conditionals select generic, BSD-specific, compatibility, or `sys_ni_syscall` handlers.

## State And Side Effects

Major mutable state:

- `capabiltyMode`: set by `sys_cap_enter`, read by `VG_(get_capability_mode)`. The spelling is `capabiltyMode` in the source.
- Thread state fields: `status`, `err_disablement_level`, `os_state.lwpid`, `os_state.threadgroup`, `os_state.valgrind_stack_base`, `os_state.valgrind_stack_init_SP`, `os_state.exitcode`, `exitreason`, and `thread_name`.
- File descriptor state: wrappers for `open`, `openat`, `socket`, `accept`, `pipe`, `kqueue`, `shm_open`, `kmq_open`, `timerfd_create`, `closefrom`, `close_range`, and others call `ML_(fd_allowed)`, close disallowed fds, and record opens/closes when `VG_(clo_track_fds)` is enabled.
- Signal state: `sys_sigprocmask` calls `VG_(do_sys_sigprocmask)` directly; `sigsuspend`, `pselect`, and `ppoll` replace client masks with sanitized heap copies; `thr_kill`, `thr_kill2`, and `pdkill` request signal polling.
- AIO state: `iocb_table` tracks `aio_read` control blocks and `iocbv_table` tracks `aio_readv`; `aio_return` removes entries and marks read buffers or iovec targets written.
- Proc/sysctl virtualization state: uses `VG_(resolved_exename)`, `VG_(client_auxv)`, `VG_(get_usrstack)`, `VG_(getpid)`, `VG_(cl_cmdline_fd)`, and slash-proc state to return guest-appropriate paths, stack addresses, command line contents, and ps strings.
- Capability-mode side effects: `sys_cap_enter` emits a one-time warning, sets `capabiltyMode`, and calls `VG_(load_all_debuginfo)()` before entering Capsicum restrictions.

## Syscall Families Covered

Path and fd syscalls:

- `open`/`openat` special-case `/proc/curproc/file`, `/proc/<pid>/file`, and `/proc/*/cmdline`; deny writes to the running executable; duplicate the synthetic command-line fd; and record new fds.
- `readlink`/`readlinkat` can synthesize the resolved executable path for proc file links.
- Many `*at` wrappers use `ML_(fd_at_check_allowed)` for directory-fd validation and then validate path strings.
- `closefrom` and `close_range` emulate or split calls to avoid closing Valgrind-owned stderr/log/xml descriptors, then update fd tracking.
- `fexecve` resolves the fd path and mode, checks script/readability and executable permissions, and then delegates to `handle_pre_sys_execve`.

Socket and networking:

- `recvmsg`, `sendmsg`, `recvfrom`, `accept`, `accept4`, `getpeername`, `getsockname`, `socketpair`, `connect`, `bind`, `setsockopt`, and `getsockopt` mostly delegate detailed sockaddr/iovec checks to generic syswrap helpers.
- SCTP wrappers validate message buffers, sockaddr data, iovecs, optional `sctp_sndrcvinfo`, msg flags, and output lengths.
- `bindat` and `connectat` add fd-at style checks before sockaddr validation.

Signals and threads:

- `sigprocmask`, `sigsuspend`, `sigpending`, `sigtimedwait`, `sigwaitinfo`, `sigwait`, and `sigaction` implement FreeBSD signal ABI validation and route mask/action changes through Valgrind signal machinery where needed.
- `thr_create` and `thr_suspend` are explicitly unsupported and return `ENOSYS` after user messages.
- `thr_exit` marks the current Valgrind thread as exiting without making a raw syscall in the wrapper.
- `thr_kill` and `thr_kill2` validate signal numbers, specially handle `SIGKILL` via `ML_(do_sigkill)`, force slow syscall handling, and poll for signals.
- `thr_set_name` updates Valgrind's `ThreadState.thread_name`.

Memory, time, and scheduling:

- `clock_gettime`, `clock_getres`, `timer_create`, `timer_settime`, `timer_gettime`, `clock_nanosleep`, `timerfd_*`, `futimens`, `utimensat`, and related wrappers perform straightforward timespec/itimerspec read-write annotations.
- `minherit` marks the target range writable before and after the syscall.
- `getrlimitusage` post-processes `RLIMIT_NOFILE`, `RLIMIT_DATA`, and `RLIMIT_STACK` to return Valgrind-adjusted values.
- `_umtx_op` has a large switch for FreeBSD userland synchronization operations, marking different mutex/condvar/rwlock/semaphore structures read or written and setting blocking/restart flags where appropriate.

IPC and AIO:

- SysV semaphore/message/shared-memory wrappers cover both old FreeBSD 7 compatibility structs and current structs, delegating semctl details to generic helpers.
- AIO wrappers validate `aiocb`, fd, buffers, vectors, and timeouts. `aio_read`/`aio_readv` defer final output marking until `aio_return`.
- Some AIO paths carry source TODOs around cancellation semantics, premature `aio_return`, and `lio_listio` per-entry read/write behavior.

Filesystem metadata and attributes:

- Stat and filesystem-stat wrappers cover FreeBSD 11 compatibility layouts and current layouts.
- File-handle APIs (`getfh`, `lgetfh`, `fhopen`, `fhstat`, `fhstatfs`, `getfhat`, `fhlink`, `fhlinkat`, `fhreadlink`) validate handles and output buffers.
- ACL and extended attribute wrappers validate path/fd/link variants and mark ACL/data/list buffers as read or written.
- Kernel module and environment APIs (`mod*`, `kld*`, `kenv`, `utrace`) validate their struct/string buffers; `utrace` includes a local workaround struct for rtld tracing.

Capability and process descriptor APIs:

- `cap_rights_get`, `cap_rights_limit`, `cap_ioctls_*`, and `cap_fcntls_*` validate fd access and rights arrays.
- `pdfork`, `pdkill`, `pdgetpid`, and `pdwait` validate process descriptors and output memory, with `pdfork` doing fork bookkeeping directly.
- Jail wrappers validate jail iovec inputs or jail descriptor fds.

## Dependencies

This chunk depends heavily on Valgrind core APIs:

- Core state and scheduling: `VG_(threads)`, `VG_(scheduler)`, `VG_(acquire_BigLock)`, `VG_(exit_thread)`, `VG_(reap_threads)`, `VG_(nuke_all_threads_except)`, `VG_(count_living_threads)`.
- Stack and address-space management: `VG_(am_alloc_VgStack)`, `ML_(call_on_new_stack_0_1)`, `VG_(get_usrstack)`, `VG_(get_client_stack_max_size)`.
- Signal machinery: `VG_(sigfillset)`, `VG_(sigprocmask)`, `VG_(do_sys_sigprocmask)`, `VG_(do_sys_sigaction)`, `VG_(sanitize_client_sigmask)`, `ML_(client_signal_OK)`, `ML_(do_sigkill)`.
- Syscall framework: `SysRes`, `SyscallStatus`, `ARGn`/`RES` macros, `PRE_*`/`POST_*` macros, `SET_STATUS_*`, `Sf*` flags, and generic syswrap helpers.
- fd/path helpers: `ML_(fd_allowed)`, `ML_(fd_at_check_allowed)`, `ML_(record_fd_*)`, `ML_(get_fd_count)`, `VG_(resolve_filename)`, `VG_(resolve_filemode)`, `VG_(realpath)`, `VG_(resolved_exename)`.
- FreeBSD ABI definitions from `pub_core_vki.h`, `pub_core_vkiscnums.h`, and private FreeBSD syswrap headers for syscall numbers, structs, flags, and architecture conditionals.

## Risks And Notable Issues

- `sys_openat` appears to check `/proc/<pid>/file` using `ARG1` instead of the path argument `ARG2` when setting `proc_curproc_file`. That makes the proc-file special case suspicious for `openat`.
- `sys_cap_rights_get` writes output memory in `POST` at `ARG2`, but the rights pointer is `ARG3`; this looks like a likely annotation bug.
- `sys_pdwait` declares five syscall arguments but tests `ARG6` in `PRE` and `POST` while using `ARG5` for `infop`; the `ARG6` checks are unreachable/wrong for the documented signature.
- `sys_adjtime` uses `ARG1` for `olddelta` pre/post writes when the old-delta pointer is `ARG2`; this looks like an output annotation bug.
- `sys_abort2` reads `why` from `ARG2` and sizes `args` from `ARG2`, but the printed/signature comments say `why` is `ARG1`, `nargs` is `ARG2`, and `args` is `ARG3`.
- `sys_inotify_add_watch_at` calls `ML_(fd_at_check_allowed)` with `SARG1` and a path pointer derived from `ARG2`, but the documented signature has `fd`, `dfd`, `path`; the directory fd/path check likely should involve `SARG2` and `ARG3`.
- Several wrappers mark full requested buffers written in `POST` rather than using `RES`, for example `getrandom`, some extattr getters/listers, `kmq_timedreceive`, `fhreadlink`, and `__realpathat`. This may over-approximate initialized memory if kernels return partial lengths.
- `sys___sysctlbyname` comments out `POST_MEM_WRITE` for `oldlenp` in the oldp+oldlenp case, unlike `sys___sysctl`, which may miss the updated length annotation.
- `sys_lio_listio` currently reads each non-null list entry as `ARG3 * sizeof(struct vki_aiocb)` rather than one `aiocb`, and TODOs say per-entry read/write effects are unresolved.
- AIO cancellation and premature `aio_return` behavior is explicitly unresolved; pending read tracking may be removed even when a read has not completed.
- `_umtx_op` contains many hand-coded structure sizes and comments expressing uncertainty around restart behavior, wake operations, and robust-list size handling. This is high-risk because it models synchronization and blocking behavior.
- Several TODO/unimplemented areas remain visible: `nfssvc`, `ntp_adjtime`, ffclock syscalls, `ntp_gettime`, MAC/audit/ksem families, SCTP peeloff/sendmsg_iov, `gssd_syscall`, and `pdrfork`.

## Unresolved Cross-Chunk References

- The syscall table continues after line 7820; later mappings, the fake sigreturn entry, and `ML_(get_freebsd_syscall_entry)` are outside this chunk.
- Architecture-specific wrappers referenced in the table or comments, such as `sys_sysarch`, `sys_rfork`, `sys_thr_new`, `sys_sendfile`, `sys_pread`, `sys_mmap`, `sys_procctl`, `sys_wait6`, `sys_mknodat`, cpuset variants, and others, are likely defined in other source files or later/conditional chunks.
- Generic wrappers (`sys_read`, `sys_write`, `sys_execve`, `sys_poll`, `sys_mmap`, etc.) and helper implementations (`ML_(generic_PRE_*)`, `ML_(fd_at_check_allowed)`, `handle_pre_sys_execve`) are external to this chunk.
- FreeBSD ABI constants and struct layouts are external in `vki` headers; correctness of memory sizes depends on those definitions.
- File end logic after this range determines the final dispatch lookup behavior and any remaining table entries for syscalls 368 onward.


### chunk_a5316ff436d0_0002 lines 7821-8135

# Chunk Research: chunk_a5316ff436d0_0002

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-freebsd.c`
Line range: 7821-8135

## Scope

This chunk is the final slice of Valgrind's FreeBSD syscall wrapper implementation. It continues and closes `ML_(syscall_table)`, covering syscall slots 368-602 plus Valgrind's fake signal-return slot 1000, then defines `ML_(get_freebsd_syscall_entry)`.

Most of the visible code is a designated-initializer table mapping FreeBSD syscall numbers to wrapper pairs. Comments identify obsolete (`obs`) and unimplemented (`unimpl`/`unimp`) syscall numbers that intentionally receive no table entry. The chunk ends the FreeBSD-only compilation block with `#endif // defined(VGO_freebsd)`.

## APIs And Data Defined

- `ML_(syscall_table)` entries in this range map `__NR_*` syscall constants to either FreeBSD-specific wrappers via `BSDX_`/`BSDXY` or generic wrappers via `GENX_`/`GENXY`.
- `BSDX_(sysno, name)` creates a table entry with only a `vgSysWrap_freebsd_<name>_before` handler.
- `BSDXY(sysno, name)` creates both `before` and `after` handlers for syscalls with post-call memory/status processing.
- `GENX_` and `GENXY` use generic Valgrind syscall wrappers rather than FreeBSD-specific wrappers. In this chunk they are used for FreeBSD 14 group syscalls when the corresponding `__NR_freebsd14_*` constants exist, for `pdrfork` mapped to `sys_ni_syscall`, and for `renameat2`.
- `ML_(get_freebsd_syscall_entry)(UInt sysno)` is the exported lookup helper declared for FreeBSD builds. It returns a `const SyscallTableEntry *` for implemented wrappers and `NULL` for out-of-range or absent entries.

The syscall families visible in this chunk include extended attributes, access checks, mounts, kernel environment, UUID generation, sendfile, old FreeBSD 11 filesystem-stat compatibility calls, ACLs, signal/context operations, thread primitives, jail operations, POSIX message queues, SCTP helpers, file I/O, memory mapping, shared memory, CPU sets, `*at` path operations, Capsicum capabilities, process descriptors, resource controls, wait6, kqueue/kevent updates, random bytes, file-handle operations, copy/splice-like file range controls, timerfd, kcmp, credential/jail descriptor operations, kexec, and `renameat2`.

## Control Flow

There is no syscall wrapper body control flow in the table entries themselves. The table encodes dispatch metadata consumed by Valgrind's central syscall path.

The lookup flow is:

1. `ML_(get_freebsd_syscall_entry)` computes `syscall_table_size` from `sizeof(ML_(syscall_table)) / sizeof(ML_(syscall_table)[0])`.
2. If `sysno` is less than that array size, it takes `&ML_(syscall_table)[sysno]`.
3. If the selected entry has `before == NULL`, the helper returns `NULL`, treating the slot as absent even though it lies inside the sparse table's allocated range.
4. Otherwise it returns the selected `SyscallTableEntry`.
5. For any `sysno` greater than or equal to the array size, it returns `NULL`.

The designated initializer for `__NR_freebsd_fake_sigreturn` at slot 1000 expands the table size to include sparse holes between the last normal FreeBSD syscall and the fake Valgrind syscall. Those holes are valid array indices but have zero-initialized `before` fields, so they resolve to `NULL`.

Conditional flow is compile-time only: entries for `setgroups` and `getgroups` are present only when `__NR_freebsd14_setgroups` or `__NR_freebsd14_getgroups` are defined.

## State And Data Effects

- The chunk defines static dispatch data, not mutable runtime state.
- Runtime state is affected indirectly when central syscall dispatch uses returned entries to run pre-call and optional post-call wrappers.
- Entries created with `BSDXY` or `GENXY` are expected to validate/mark guest memory before the real syscall and then mark kernel-written output memory after successful return. Examples in this chunk include `extattr_get_*`, `sigaction`, `getcontext`, `swapcontext`, `kmq_timedreceive`, `pread`, `shm_open`, `cpuset_get*`, `openat`, capability getters, `pselect`, resource-control getters, `wait6`, stat-family calls, `kevent`, `getrandom`, file-handle readlink/stat calls, `__sysctlbyname`, `aio_readv`, timerfd getters, `getrlimitusage`, and `pdwait`.
- Entries created with `BSDX_` or `GENX_` only install pre-call handling. These still may validate inputs, adjust syscall arguments, check file-descriptor policy, set failure status, or record Valgrind bookkeeping before allowing the kernel call.
- Commented obsolete and unimplemented syscall slots intentionally leave zero-filled entries. Their state effect is that the caller will receive `NULL` from the FreeBSD lookup helper and fall back to Valgrind's bad-syscall handling.

## Dependencies

- `SyscallTableEntry`, `GENX_`, `GENXY`, `BSDX_`, and `BSDXY` are defined in `sources/valgrind/coregrind/m_syswrap/priv_types_n_macros.h`.
- Every named wrapper in this table must have matching `vgSysWrap_freebsd_*` or `vgSysWrap_generic_*` pre/post functions generated by the wrapper macros earlier in this file or in generic syscall wrapper code.
- `__NR_*` constants come from the FreeBSD syscall-number headers included elsewhere in the build. Compile-time guards around FreeBSD 14 group syscalls are necessary because those constants are not always available.
- `ML_(get_freebsd_syscall_entry)` is declared in `priv_types_n_macros.h` under `VGO_freebsd` and called by the central `get_syscall_entry` in `sources/valgrind/coregrind/m_syswrap/syswrap-main.c`.
- The fake signal-return entry depends on the FreeBSD-specific `sys_fake_sigreturn` wrapper and the Valgrind-reserved `__NR_freebsd_fake_sigreturn` number.

## Risks And Invariants

- The syscall number in each `__NR_*` macro must match the comment and FreeBSD ABI. A wrong number silently dispatches the wrong wrapper for a client syscall.
- Sparse table holes are intentional. Any lookup change that returns a zero-initialized table entry instead of `NULL` for `before == NULL` would bypass bad-syscall handling and likely dereference a null handler.
- `BSDX_` versus `BSDXY` is semantically important. Choosing `BSDX_` for a syscall that writes guest memory can miss post-call definedness updates; choosing `BSDXY` requires a correct post wrapper.
- Compatibility entries such as `freebsd11_*`, `freebsd13_swapoff`, and FreeBSD 14 `getgroups`/`setgroups` need to preserve version-specific ABI structure layouts and syscall numbers.
- The fake sigreturn entry at index 1000 makes `syscall_table_size` much larger than the highest normal syscall. This is safe only because holes are checked by `sys->before == NULL`.
- `pdrfork` is deliberately mapped to `sys_ni_syscall` because the nearby comment says rfork support is partial. Implementing or remapping it requires cross-checking rfork/pd semantics outside this chunk.
- The visible `pdwait` post wrapper just above the table appears to gate `wrusage`/`infop` marking using later arguments; correctness of that wrapper's argument tests is outside the table but directly affects the `BSDXY(__NR_pdwait, sys_pdwait)` entry in this range.

## Unresolved Cross-Chunk References

- The start of `ML_(syscall_table)`, syscall slots 0-367, macro undefinitions, and most wrapper bodies are in earlier chunks of `syswrap-freebsd.c`.
- The definitions of `PRE(...)`, `POST(...)`, and individual wrappers named by this table are outside this requested range, so detailed per-syscall memory annotations cannot be verified from this chunk alone.
- Central dispatch behavior after this helper returns `NULL` or a valid entry is implemented in `syswrap-main.c`, not here.
- FreeBSD syscall-number availability and ABI versioning come from included platform headers outside this chunk.
- The exact semantics of fake sigreturn and the reason for reserving slot 1000 depend on earlier FreeBSD signal-wrapper code.

