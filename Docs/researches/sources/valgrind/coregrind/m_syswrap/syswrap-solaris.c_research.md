# Research: sources/valgrind/coregrind/m_syswrap/syswrap-solaris.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a917ad30ecb_0001: lines 1-7532
- chunk_79889fbce194_0002: lines 7533-11151

## Synthesized Findings

### chunk_6a917ad30ecb_0001 lines 1-7532

# Chunk Research: chunk_6a917ad30ecb_0001

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-solaris.c`

Line range: 1-7532

## Scope

This chunk covers the start of Valgrind's Solaris syscall wrapper implementation through the beginning of `PRE(sys_getpagesizes)`. It includes Solaris thread bootstrap/teardown, context save/restore, stack and schedctl bookkeeping, door descriptor metadata structures, syscall wrapper declarations, and a large set of PRE/POST wrappers for process, filesystem, IPC, signal, VM, ELF object mapping, LWP, STREAMS, and synchronization syscalls.

The final lines in this chunk stop mid-function at the `PRE(sys_getpagesizes)` register declaration. The full `sys_getpagesizes` implementation is outside this chunk.

## APIs and Entry Points

- Runtime/thread entry points:
  - `VG_(main_thread_wrapper_NORETURN)`, `ML_(start_thread_NORETURN)`, `run_a_thread_NORETURN`, and `thread_wrapper` bootstrap Valgrind-managed Solaris LWPs onto Valgrind stacks and enter `VG_(scheduler)`.
  - `ML_(allocstack)` lazily allocates per-thread Valgrind stacks via `VG_(am_alloc_VgStack)`.
  - `VG_(cleanup_thread)` releases x86 Solaris GDT state.
  - `VG_(syswrap_init)` registers the child post-fork cleanup hook for schedctl pages.
- Context and stack APIs:
  - `VG_(save_context)` writes a complete client `vki_ucontext_t`, including flags, old context, sigmask, stack, and machine context.
  - `VG_(restore_context)` consumes a client `vki_ucontext_t`, updates oldcontext, signal mask, altstack/client stack, architecture state, and marks dead stack bytes on stack unwinds.
  - `set_stack` updates Valgrind's known client stack bounds and stack registration ID.
- Address-space/data APIs:
  - `VG_(change_mapping_ownership)` converts startup kernel/shared anonymous mappings from Valgrind-owned to client-owned memory and emits `VG_TRACK(new_mem_startup)`.
  - `VG_(setup_client_dataseg)` creates the Solaris `brk` data segment plus one-page reservation.
  - `VG_(track_client_dataseg)` announces and initially kills the brk range for the active tool.
  - `ML_(fletcher32)` and `ML_(fletcher64)` provide checksum helpers.
- Door tracking APIs:
  - `OpenDoor` records server doors by server procedure and client doors by fd plus optional memory hooks.
  - `door_record_server`, `door_record_client`, `door_record_revoke`, `door_record_server_fattach`, `door_find_by_proc`, and `door_find_by_fd` maintain a global linked list. In this chunk the list is created and partly maintained; later door syscall wrappers are outside this chunk.
- Syscall wrappers:
  - The chunk declares the Solaris syscall wrapper templates and implements wrappers from `sys_exit` through the opening of `sys_getpagesizes`.
  - Wrapper families covered include spawn/exec/fork, open/openat/proc fakes, stat/readlink/mount/path APIs, SysV shared memory and semaphores, ioctl, fcntl, signal APIs, context APIs, priocntl, mmap/mmapobj/memcntl, STREAMS messages, LWP creation/control/private storage, LWP semaphores/mutexes/conds, and pread/pwrite.

## Control Flow

- Thread lifecycle starts in `VG_(main_thread_wrapper_NORETURN)` for tid 1 or `ML_(start_thread_NORETURN)` for new LWPs. Both allocate/use a Valgrind stack and call `run_a_thread_NORETURN`.
- `thread_wrapper` acquires the Big Lock, initializes per-thread error reporting and `os_state.lwpid/threadgroup`, then runs `VG_(scheduler)`. On return it expects the thread to be exiting but still runnable/running under Valgrind.
- `run_a_thread_NORETURN` performs shutdown logic after scheduler return:
  - Counts non-daemon and daemon living threads.
  - Marks schedctl pages unmapped for tools, deregisters client stacks, and sends `VG_TRACK(pre_thread_ll_exit)`.
  - If this is the last non-daemon thread, it invokes `m_main` shutdown actions and may convert a thread exit into process exit if only daemon threads remain.
  - Otherwise it calls `VG_(exit_thread)` and uses inline architecture-specific Solaris `lwp_exit` assembly after marking the `ThreadState` empty.
- Syscall wrappers follow the Valgrind PRE/POST pattern:
  - PRE wrappers print syscall traces, declare register usage, validate pointer ranges, define memory read/write expectations for tools, enforce fd policy, sometimes emulate or short-circuit the syscall, and set scheduler flags such as `SfMayBlock`, `SfPollAfter`, and `SfNoWriteResult`.
  - POST wrappers mark kernel-written buffers defined and update Valgrind state such as fd tracking, thread names, memory mappings, signal masks, or IPC mappings.
- `sys_spawn` is heavily emulated before issuing the native syscall:
  - Validates `kspawn_attr_t`, file actions, path, and compact Solaris argenv format.
  - Splits argenv into argv/envp arrays, optionally rewrites them to invoke the Valgrind launcher, removes Valgrind preload environment, reconstructs argenv, and merges signal disposition/mask state into spawn attributes.
- `sys_execve` performs extensive preflight because failure after state mutation is unrecoverable:
  - Handles filename or fd-based exec, checks argv/envp, validates executable and setuid policy, tears down gdbserver, nukes other threads, rewrites argv/envp when tracing children, installs real signal dispositions/mask, then calls native `execve`.
  - If native exec fails after this point, Valgrind prints diagnostics and exits with code 101.
- `sys_forksys` handles fork and vfork-like subcodes:
  - Rejects forkall.
  - For vfork, translates to fork plus a pipe handshake via `VG_(vfork_fildes_addr)`.
  - Runs atfork pre/parent/child handlers and optionally discovers a DTrace scratch mapping in the child.
- `sys_lwp_create` creates a Valgrind `ThreadState`, allocates a Valgrind stack, copies parent guest state, informs the tool with `pre_thread_ll_create`, restores the user-provided context into the child, builds a start context, and calls native `lwp_create`.
- `sys_getsetcontext` emulates get/set context variants in-process:
  - `GETCONTEXT` calls `VG_(save_context)` and returns success.
  - `SETCONTEXT` with NULL requests thread exit; otherwise restores state, suppresses result writeback, polls for signals, and checks signal-frame return.
  - `GETUSTACK` and `SETUSTACK` read/write the cached ustack pointer; `SETUSTACK` can finalize a new thread's stack and trigger `pre_thread_first_insn`.
- `sys_mmapobj` does not call the kernel for interpreted mappings. It parses ELF headers/program headers and maps file/BSS segments using the address-space manager so mappings land in Valgrind-friendly address ranges.

## State and Data Mutations

- `VG_(threads)[tid].os_state` is central:
  - `lwpid`, `threadgroup`, `parent`, `daemon_thread`, `exitcode`, `schedctl_data`, `valgrind_stack_base`, `valgrind_stack_init_SP`, `ustack`, `stk_id`, `oldcontext`, and x86 `thrptr` are all read or updated in this chunk.
- Thread status transitions:
  - `VgTs_Init` to runnable scheduler execution in `thread_wrapper`.
  - Exiting threads become `VgTs_Zombie` via `VG_(exit_thread)` and finally `VgTs_Empty` immediately before native `lwp_exit`.
  - Failed `lwp_create` returns the child slot to `VgTs_Empty`.
- Signal state:
  - `tst->sig_mask` and `tmp_sig_mask` are inherited on LWP creation.
  - `sys_sigprocmask`, `sys_lwp_sigmask`, `sys_sigaction`, `sys_sigsuspend`, `sys_sigresend`, `sys_sigsendsys`, and LWP signal wrappers integrate client-visible signal state with Valgrind's signal machinery.
  - `sys_sigresend` temporarily substitutes a static block-all mask, saves the requested mask in `ARG4`, and applies it in POST.
- Stack state:
  - Client stacks are registered/changed/deregistered with `VG_(register_stack)`, `VG_(change_stack)`, and `VG_(deregister_stack)`.
  - Main-thread oversized or zero-size stack requests are clamped to `VG_(clstk_max_size)`.
  - `restore_context` can mark old stack ranges dead after stack pointer movement.
- Brk/data state:
  - `brk_segment_established` gates initial data segment creation.
  - `VG_(brk_base)` and `VG_(brk_limit)` define Solaris brk bounds; `sys_brk` expands by adding anonymous pages and moving the reservation, shrinks lazily by zeroing and marking dead memory.
- Address-space/tool state:
  - Mappings are announced via `ML_(notify_core_and_tool_of_mmap)`, `ML_(notify_core_and_tool_of_munmap)`, `VG_TRACK(new_mem_*)`, `VG_TRACK(die_mem_*)`, and `VG_(di_notify_mmap)`.
  - `clean_schedctl_data` clears cached schedctl addresses after fork in the child and notifies aspacemgr if those pages still exist.
- File descriptor state:
  - Open-like wrappers use `POST_newFd_RES`, `ML_(fd_allowed)`, `ML_(fd_at_check_allowed)`, and fd tracking helpers.
  - `sys_close` revokes door records before/around generic close handling.
  - Pipe/fcntl dup/open/mknod wrappers close disallowed fds and convert success into `EMFILE` when Valgrind fd policy rejects them.
- Door state:
  - The global `doors_recorded` linked list and `nr_doors_recorded` counter are updated on door record create/revoke and fattach detection through namefs mount handling.
- Thread names:
  - `sys_lwp_name` POST for set-name reallocates `tst->thread_name` from the user-provided name.

## Dependencies

- Core Valgrind headers and subsystems:
  - Thread state, scheduler, Big Lock, syscall wrapper macros, signal machinery, stack registry, gdbserver, aspacemgr, debuginfo, fd tracking, tool instrumentation callbacks, and client state.
- Solaris VKI types/constants:
  - `vki_ucontext_t`, `vki_stack_t`, `vki_sigset_t`, `vki_sigaction_*`, `vki_stat`, `vki_statvfs`, SysV IPC structures, STREAMS structures, LWP mutex/cond/sema structures, ELF headers, mmapobj result structures, priocntl structures, and many `VKI_*` constants.
- Generic syswrap helpers:
  - Shared implementations for close, mmap, shm attach/detach, semaphore operations, argv/envp checking, unknown ioctl handling, fd validation, signal killing, and exec checking.
- Platform-specific architecture helpers:
  - x86 Solaris GDT setup/cleanup/update and inline `int $0x91` syscall path.
  - amd64 Solaris FS base handling and inline `syscall` path.
  - `ML_(save_machine_context)`, `ML_(restore_machine_context)`, and `ML_(setup_start_thread_context)` must match the ABI details implied by context and LWP creation.
- Native syscall and libc-like helpers:
  - Direct native calls through `VG_(do_syscall*)`, `VG_(open)`, `VG_(pread)`, `VG_(pwrite)`, `VG_(dup)`, `VG_(pipe)`, `VG_(safe_fd)`, `VG_(fstat)`, `VG_(resolve_filename)`, `VG_(sigaction)`, `VG_(sigprocmask)`, and related wrappers.
- Conditional build symbols heavily shape coverage:
  - Examples include `SOLARIS_SPAWN_SYSCALL`, `SOLARIS_OLD_SYSCALLS`, `SOLARIS_FREALPATHAT_SYSCALL`, `SOLARIS_PROC_CMDLINE`, `SOLARIS_SHM_NEW`, `SOLARIS_LWP_NAME_SYSCALL`, `SOLARIS_UTIMESYS_SYSCALL`, `SOLARIS_UTIMENSAT_SYSCALL`, `SOLARIS_UUIDSYS_SYSCALL`, `SOLARIS_GETRANDOM_SYSCALL`, `SOLARIS_MODCTL_MODNVL`, `SOLARIS_LWP_SIGQUEUE_SYSCALL`, `VGP_x86_solaris`, and `VGP_amd64_solaris`.

## Wrapper Coverage Highlights

- `/proc` virtualization:
  - `handle_auxv_open` redirects `/proc/<pid>/auxv` and `/proc/self/auxv` to a cloned Valgrind auxv fd and rejects write opens.
  - `handle_psinfo_open` opens real psinfo, patches command/name/argc/argv fields, writes the fake psinfo fd, and returns a duplicate.
  - Optional `handle_cmdline_open` returns the startup fake cmdline fd.
  - `sys_readlinkat` fakes `/proc/<pid>/path/a.out` and `/proc/self/path/a.out` to `VG_(resolved_exename)`.
- Filesystem/path wrappers:
  - `linkat`, `symlinkat`, `faccessat`, `mknodat`, `fchownat`, `renameat`, `unlinkat`, `fstatat`, `openat`, `fchmodat`, `mkdirat`, `utimensat`, and `utimesys` carefully cast Solaris fd arguments to 32-bit `Int` on 64-bit builds and use at-fd validation that ignores fds for absolute paths.
- IPC wrappers:
  - `shmsys` handles attach/control/detach/get/ids and optional newer Solaris OSM/advice variants with generic shm helpers.
  - `semsys` handles control/get/op/ids/timedop with generic sem helpers.
- ioctl:
  - Covers selected pool, mount, tty, STREAMS, socket interface, filio, crypto, dtrace, and devinfo commands; unknown commands fall back to `ML_(PRE_unknown_ioctl)`.
  - Several ioctl paths intentionally use field-level reads/writes to avoid marking output lengths as input.
- STREAMS:
  - `getmsg`, `putmsg`, `getpmsg`, and `putpmsg` inspect nested `strbuf` fields and mark pointed-to buffers according to maxlen/len.
- Scheduling/privilege/system:
  - `tasksys`, `privsys`, `ucredsys`, `sysfs`, `systeminfo`, `sysconfig`, `priocntlsys`, `modctl`, and optional `system_stats` are decoded by subcommand/opcode.
- LWP:
  - Thread creation, exit, suspend/continue, self, private TLS pointer, signal masks, waits, semaphores, mutex wakeups, condition waits/signals/broadcasts, and signal queue/kill are wrapped with tool memory annotations and scheduler flags.

## Risks and Edge Cases

- The file contains many `VG_(unimplemented)` exits for unsupported Solaris subcommands, flags, object formats, priocntl classes/keys, module operations, forkall, and some TLS bases. These are intentional hard stops but are compatibility risks.
- `sys_execve` admits it cannot recover after native `execve` failure once state has been mutated. Preflight checks reduce but do not eliminate this risk.
- `sys_spawn` has complex manual reconstruction of Solaris compact argenv format and attribute blocks. Offset/size mistakes would corrupt child argv/envp or file actions. There is also an apparent macro undef typo: `COPY_STRING_TO_ARGENV` is defined, but the code undefines `COPY_STRING_TOARGENV`.
- `sys_brk` relies on non-page-aligned `VG_(brk_base)` fixups, a trailing reservation segment, and lazy shrink zeroing. Any divergence from aspacemgr assumptions could expose stale initialized memory or break heap growth.
- `mmapobj_process_phdrs` temporarily lowers `VG_(clo_sanity_level)` because it maps multiple segments. Errors during partial mapping attempt cleanup, but the cleanup loop and mapping sizes rely on populated result entries and program-header order.
- `mmapobj_process_phdrs` supports only ELF `ET_EXEC`/`ET_DYN`, normal `e_phnum`, power-of-two alignment, non-overlapping load segments, and `MMOBJ_INTERPRET` without padding. Unsupported objects return `ENOTSUP` or abort as unimplemented.
- Several POST handlers compute written string sizes with `VG_(strlen)` on kernel-filled pointers. This is normal in Valgrind wrappers but assumes successful syscall output is well-formed and dereferenceable.
- Some memory annotations are explicitly pessimistic or optimistic:
  - `priocntlsys` notes full `pcparms_t` read/write is not always accurate.
  - `privsys(GETIMPLINFO)` marks the entire requested buffer as written because the true kernel output size is not readily known.
  - `ioctl(DINFOUSRLD)` comments that the PRE write size is unknown, while POST marks `RES` bytes.
- `sys_sigsendsys` appears to validate `ARG1` with `ML_(client_signal_OK)` even though the signal argument is `ARG2`; this may be a bug or macro/ABI subtlety requiring cross-check.
- `sys_lwp_private` stores the TLS pointer in an `int thrptr` local even though the source is address-sized on amd64. This merits cross-architecture review.
- Several wrappers set `SfMayBlock` broadly to keep scheduler behavior safe; misuse or omission around signal delivery can lead to incorrect `VgTs_WaitSys` state and async signal handling problems.
- Door tracking is a shared global list with no local locking in these helpers. Correctness depends on syscall wrapper execution under Valgrind's normal thread serialization.

## Unresolved Cross-Chunk References

- `PRE(sys_getpagesizes)` begins at the end of this chunk and is incomplete. Its POST wrapper and behavior must be researched in the next chunk.
- Later door syscall wrappers (`sys_door`) and repository-door memory hooks are only referenced indirectly through the door tracking structures here; complete door_call/door_return behavior is outside this chunk.
- The syscall table and fasttrap table are outside this range, so the exact registration of wrappers implemented here is unresolved in this chunk.
- Socket wrappers, zone/pset/port/poll/acl/audit/timer/facl/schedctl and many later Solaris wrappers are declared here but implemented after line 7532.
- Architecture-specific helpers declared elsewhere are required to understand exact register effects:
  - `ML_(save_machine_context)`, `ML_(restore_machine_context)`, `ML_(setup_start_thread_context)`, `ML_(setup_gdt)`, `ML_(update_gdt_lwpgs)`, and `ML_(cleanup_gdt)`.
- Generic syswrap helpers supply important behavior not visible here:
  - fd tracking, generic close, generic mmap, shm/sem helpers, signal helpers, argv/envp scanning, exec preflight, and mmap notify helpers.
- Startup initialization of fake proc fds (`VG_(cl_auxv_fd)`, `VG_(cl_psinfo_fd)`, optional `VG_(cl_cmdline_fd)`), `VG_(brk_base)`, `VG_(brk_limit)`, launcher paths, and vfork handshake storage comes from other source files.


### chunk_79889fbce194_0002 lines 7533-11151

# Chunk Research: chunk_79889fbce194_0002

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-solaris.c`
Line range: 7533-11151

## Scope

This chunk is the final large Solaris-specific syswrap section. It begins in the tail of `PRE(sys_getpagesizes)`, completes that wrapper's post hook, then defines many `PRE(...)` and `POST(...)` syscall wrappers for Solaris locality groups, resource usage, event ports, polling, Trusted Extensions labels, ACLs, audit control, timers, doors, processor sets, zones, sockets, user-user copy, unmount, and fasttrap calls. It then closes the PRE/POST macro region and defines the Solaris syscall and fasttrap dispatch tables plus `ML_(get_solaris_syscall_entry)`.

The chunk is mostly syscall metadata: each wrapper tells Valgrind which guest registers are read, which client memory ranges are read before the syscall, which ranges are written by the kernel, which syscalls may block, and how returned file descriptors or kernel-created mappings should be recorded.

## APIs And Dispatch Entries

Visible wrappers and helper APIs:

- `PRE/POST(sys_getpagesizes)` annotates the `getpagesizes` output array.
- `PRE/POST(sys_lgrpsys)` handles locality group subcodes: `MEMINFO`, `GENERATION`, `VERSION`, and `SNAPSHOT`.
- `PRE/POST(sys_rusagesys)` covers getrusage variants and `GETVMUSAGE`.
- `PRE/POST(sys_port)` wraps Solaris event ports: create, associate/dissociate, send/sendn, get/getn, alert, and dispatch.
- `PRE/POST(sys_pollsys)` handles Solaris `pollsys`, including optional timeout and temporary sanitized signal-mask storage.
- `PRE/POST(sys_labelsys)` handles Trusted Extensions label syscalls such as `syslabeling`, TNDB operations, `getlabel`, `fgetlabel`, and optional clearance operations.
- `PRE/POST(sys_acl)` and `PRE/POST(sys_facl)` wrap path and fd ACL/ACE operations.
- `PRE/POST(sys_auditsys)` implements a large audit subdispatcher for BSM audit IDs, audit records, audit info, audit door fd validation, address-aware audit info, and many `auditctl` commands.
- `PRE(sys_p_online)`, `PRE(sys_sigqueue)`, clock and timer wrappers, and timer post hooks cover processor online state, queued signals, clocks, and POSIX timers.
- Door helpers `pre_check_and_close_fds`, `post_record_fds`, repository-door hooks, `door_call_*`, and `door_return_*` provide protocol-aware memory checking and fd bookkeeping for Solaris doors.
- `PRE/POST(sys_door)` is the main door subdispatcher for create, revoke, info, call, return, setparam, and several explicitly unimplemented door operations.
- `PRE/POST(sys_schedctl)` records the per-thread `schedctl` shared page and informs the address-space manager and tools about kernel-created anonymous memory.
- `PRE/POST(sys_pset)` covers processor-set management and list/info output sizing.
- `PRE/POST(sys_resolvepath)`, `PRE/POST(sys_lwp_mutex_timedlock)`, `PRE/POST(sys_lwp_rwlock_sys)`, and `PRE/POST(sys_lwp_sema_timedwait)` handle pathname resolution and timed LWP synchronization primitives.
- `PRE/POST(sys_zone)` wraps zone create/destroy/getattr/enter/list/shutdown/lookup/boot/setattr/datalink operations and optional defunct-zone operations.
- Solaris socket wrappers cover `so_socket`, `so_socketpair`, bind/listen/accept/connect/shutdown, send/recv variants, peer/name/option getters, and `setsockopt`.
- `PRE/POST(sys_lwp_mutex_unlock)`, `PRE(sys_lwp_mutex_register)`, `PRE/POST(sys_uucopy)`, and `PRE(sys_umount2)` handle the final classic syscalls in this file.
- Fasttrap wrappers include `fast_gethrtime`, `fast_gethrvtime`, `fast_gethrestime`, `fast_getlgrp`, and optional `fast_gethrt`/`fast_getzoneoffset`.
- `syscall_table[]` maps Solaris classic syscall numbers to generic, Solaris, or platform-specific wrappers via `GENX_`, `GENXY`, `SOLX_`, `SOLXY`, `PLAX_`, and `PLAXY`.
- `fasttrap_table[]` maps Solaris fasttrap numbers.
- `ML_(get_solaris_syscall_entry)(UInt sysno)` selects the classic or fasttrap table from `VG_SOLARIS_SYSNO_CLASS(sysno)`, indexes it with `VG_SOLARIS_SYSNO_INDEX(sysno)`, and returns the table entry when a `before` hook exists.

## Control Flow

Most wrappers are subcode switch statements. Unsupported subcodes call `VG_(unimplemented)(...)` and then treat the path as not reached; post wrappers generally assert with `vg_assert(0)` if a post-time subcode is impossible relative to the pre wrapper.

`sys_lgrpsys` reads or writes different fields based on the locality-group subcode. For `MEMINFO`, the wrapper first checks the top-level `vki_meminfo_t`, then uses its embedded pointers and counts to annotate input address arrays, info-request arrays, output data, and validity arrays. `SNAPSHOT` marks an output buffer and posts only `RES` bytes.

`sys_rusagesys` separates fixed-size `struct rusage` output from `GETVMUSAGE`, where the user-provided `nres` count controls the output array size. `GETVMUSAGE` is marked as may-block.

`sys_port` masks `ARG1` with `VKI_PORT_CODE_MASK` and dispatches by event-port opcode. It is strict about port fds for all operations except create and sendn, validates source fds for `PORT_SOURCE_FD`, inspects `struct file_obj` names for `PORT_SOURCE_FILE`, records new port fds after create, and only posts `sendn` error memory if the result indicates a partial failure. `PORT_GETN` uses the low 32 bits of `RES` as the returned event count.

`sys_pollsys` iterates each `pollfd`, marks `fd` and, for nonnegative fds, `events` as read, and always marks `revents` as written. If a signal set is supplied and dereferenceable, it allocates a Valgrind-owned copy, sanitizes it, and replaces `ARG4` with the copy until the post hook frees it. If the guest signal mask is not dereferenceable, `ARG4` is set to sentinel value `1` so the post hook will not free it.

`sys_labelsys`, `sys_acl`, `sys_facl`, and `sys_auditsys` are all nested subdispatchers where the chosen operation determines whether `ARG` pointers are read, written, or ignored. The audit wrapper contains the widest nested control flow in this section; `VKI_BSM_AUDITCTL` dispatches again on `ARG2` and annotates structures such as policy masks, queue controls, event class maps, audit process info, kernel audit info, and address-aware audit info.

`sys_sigqueue` does not leave execution to the common syscall path in the ordinary way. It validates the signal, handles SIGKILL against Valgrind-managed threads through `ML_(do_sigkill)`, otherwise issues `VG_(do_syscall5)` directly, stores the status with `SET_STATUS_from_SysRes`, optionally traces the queued signal, and requests signal polling after the syscall.

The door code has the most stateful control flow. Door-call pre hooks identify a door service by fd pathname or by a registered `OpenDoor` hook, then perform protocol-specific memory checks for KCF, name-service cache, repository doors, or a generic fallback. Door-call post hooks annotate response buffers and register client repository doors when descriptor passing returns a new door fd. Door-return hooks reverse the direction: they infer the door service from the current thread's stored server procedure, check server response data before `door_return`, and annotate client request data after it returns.

`sys_door` dispatches on `ARG6`. `DOOR_CALL` validates the target fd, reads the `vki_door_arg_t`, checks request data, validates and possibly pre-records released fds, and marks the receive buffer writable. `DOOR_RETURN` additionally marks stack and frame registers as read/written, calls `door_return_pre_mem_data`, handles descriptor environments, sets `tst->os_state.in_door_return`, and clears `door_return_procedure` before entering the kernel. The post hook clears `in_door_return`, updates register definedness, warns if pre-recorded fd state may now be wrong after certain failures, records server/client doors, detects kernel-created rbuf mappings, annotates returned door result data, and records returned fds.

`sys_schedctl` is another kernel-created mapping path. The post hook asserts stable per-thread `schedctl_data`, maps a page in the address-space manager if needed, optionally adds execute permission under `SOLARIS_SCHEDCTL_PAGE_EXEC`, checks neighboring redzones, then marks the exact `struct vki_sc_shared` as new tool-visible memory.

`sys_pset` and `sys_zone` preserve user-provided capacity values across the syscall by stashing counts in unused arguments or by rereading count pointers in post hooks. The pset list/info paths use `ARG6` to remember the input capacity and post only `MIN(returned_count, original_capacity)` entries. Zone list/datalink operations read a count pointer before the syscall and post arrays sized by the updated count.

Socket wrappers mostly delegate detailed memory behavior to generic socket helpers. Solaris-specific differences include extra `version` parameters, optional `SOLARIS_NEW_ACCEPT_SYSCALL` flags, `so_socket` using `generic_POST_sys_socket`, `so_socketpair` connecting two pre-existing sockets while still defending against newly returned unallowed fds, and explicit strict fd checks for `shutdown` and `getpeername`.

`ML_(get_solaris_syscall_entry)` is the final dispatch function. It chooses `syscall_table` for classic syscalls or `fasttrap_table` for fasttraps, bounds-checks the index, filters out empty entries by checking `before`, and returns `NULL` for unwrapped syscalls.

## State And Memory Effects

The wrappers mutate Valgrind syscall state through the standard syswrap macros and flags:

- `*flags` is set for blocking or special post behavior on `rusagesys(GETVMUSAGE)`, `port`, `pollsys`, `sigqueue`, timers, door calls, LWP timed locks/semaphores/rwlocks, zone/socket operations, and `umount2`.
- `ARG4` in `sys_pollsys` is deliberately rewritten to either a Valgrind-allocated sanitized signal mask or the sentinel `1`.
- `ARG6` in `sys_pset` stores original array capacities for post-time truncation in `PSET_INFO` and `PSET_LIST`.
- `ThreadState.os_state.in_door_return`, `door_return_procedure`, and `schedctl_data` are updated by door and schedctl wrappers.
- Door fd metadata is updated through `door_record_server`, `door_record_revoke`, `door_record_client`, `door_find_by_fd`, and `door_find_by_proc`.
- File-descriptor tracking is updated with `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, and `ML_(record_fd_close)` for ports, doors, sockets, and door descriptor passing.
- Address-space state is updated for kernel-created door buffers and schedctl pages through `ML_(notify_core_and_tool_of_mmap)`, `VG_(am_notify_client_mmap)`, and `VG_TRACK(new_mem_mmap, ...)`.
- Optional fasttrap post hooks call `VG_(change_mapping_ownership)(RES, False)` for returned kernel mappings.

The memory annotation surface is broad: fixed structures, arrays sized by input counts, arrays sized by returned counts, strings, nested strings inside protocol buffers, socket buffers, signal masks, fd descriptor arrays, and per-object fields in LWP synchronization primitives. Several wrappers use `ML_(safe_to_deref)` before reading guest-controlled fields that determine further memory ranges.

## Dependencies

This chunk depends on the syswrap macro environment established earlier in the file: `PRE`, `POST`, `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `POST_MEM_WRITE`, `PRE_FIELD_READ`, `POST_FIELD_WRITE`, `SET_STATUS_*`, `ARGn`, `SARGn`, `RES`, `ERR`, `SUCCESS`, `FAILURE`, and syscall flag constants.

It depends heavily on Solaris VKI definitions for syscall numbers, subcodes, structures, and constants: locality groups, resource usage, event ports, Trusted Extensions labels, ACL/ACE records, BSM audit structures, door descriptors and results, repository and nscd door protocols, schedctl shared data, processor sets, zones, sockets, LWP locks, fasttraps, and feature macros such as `SOLARIS_TSOL_CLEARANCE`, `SOLARIS_AUDITON_STAT`, `SOLARIS_REPCACHE_PROTOCOL_VERSION`, `SOLARIS_PSET_GET_NAME`, `SOLARIS_ZONE_DEFUNCT`, `SOLARIS_NEW_ACCEPT_SYSCALL`, `SOLARIS_GETHRT_FASTTRAP`, and `SOLARIS_GETZONEOFFSET_FASTTRAP`.

It also depends on Valgrind core/helper APIs:

- fd policy and tracking: `ML_(fd_allowed)`, `ML_(fd_recorded)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(record_fd_close)`, `ML_(find_fd_recorded_by_fd)`.
- generic socket helpers: `ML_(generic_PRE_sys_bind)`, `ML_(generic_PRE_sys_accept)`, `ML_(generic_POST_sys_accept)`, `ML_(generic_PRE_sys_connect)`, `ML_(generic_PRE_sys_recv*)`, `ML_(generic_POST_sys_recv*)`, `ML_(generic_PRE_sys_send*)`, `ML_(generic_PRE_sys_getsockname)`, `ML_(generic_POST_sys_getsockname)`, `ML_(generic_PRE_sys_setsockopt)`, `ML_(buf_and_len_pre_check)`, and `ML_(buf_and_len_post_check)`.
- memory/address helpers: `ML_(safe_to_deref)`, `ML_(valid_client_addr)`, `VG_(am_find_anon_segment)`, `VG_(am_find_nsegment)`, `VG_(am_notify_client_mmap)`, `ML_(notify_core_and_tool_of_mmap)`, `VG_TRACK`.
- signal and syscall helpers: `ML_(client_signal_OK)`, `ML_(do_sigkill)`, `VG_(do_syscall5)`, `VG_(sanitize_client_sigmask)`, `VG_(get_ThreadState)`, `VG_(get_SP)`.
- door registry helpers and types defined outside this chunk: `OpenDoor`, `door_find_by_fd`, `door_find_by_proc`, `door_record_server`, `door_record_client`, `door_record_revoke`, and `nr_doors_recorded`.

The final syscall table depends on wrappers defined in earlier chunks of this same file and wrappers from generic or platform-specific syswrap files. `SOLX_` and `SOLXY` select this file's Solaris wrappers; `PLAX_` and `PLAXY` select x86/amd64 Solaris wrappers; `GENX_` and `GENXY` select generic wrappers.

## Risks

- This chunk starts mid-wrapper, so the full `PRE(sys_getpagesizes)` declaration and argument-read setup are outside the line range. Any merged report should connect line 7533 back to the earlier `getpagesizes` pre hook.
- Many post hooks dereference guest pointers after syscall success using counts or fields the kernel may have changed. The intended pattern is common in syswraps, but it relies on successful syscalls returning coherent structures.
- Several array sizes are computed from signed arguments or guest fields, for example `SARG2 * minfo->mi_info_count`, `ARG4 * sizeof(...)`, `SARG4 * sizeof(int)`, or descriptor counts. Incorrect signedness or overflow handling could create wrong memory annotations.
- `sys_facl` marks only `sizeof(vki_aclent_t)` or `sizeof(vki_ace_t)` for set operations instead of `ARG3 * sizeof(...)`, unlike `sys_acl`. That may be intentional for Solaris kernel behavior, but it is visibly asymmetric and worth checking against surrounding chunks or tests.
- `sys_auditsys` post handling for `VKI_A_GETPINFO_ADDR` uses `sizeof(struct auditpinfo_addr)` while the pre path uses `struct vki_auditpinfo_addr` and `ARG4` as a length. If these differ, post definedness could be wrong.
- Door fd release bookkeeping is knowingly approximate. The code records released fds in pre wrappers because door calls can block for a long time, then warns after certain failures because the pre-recorded close information may be incorrect.
- Door protocol parsing is partial. Unknown doors either get a generic full-buffer read/write treatment or are relaxed under `--sim-hints=lax-doors`, both of which can hide real protocol requirements or cause false positives.
- Some door operations are explicitly unimplemented: bind, unbind, unrefsys, ucred, getparam, repository door return, and child/parent nscd protocol cases.
- `sys_pollsys` allocates a sanitized signal-mask copy and relies on `ARG4` sentinel discipline for freeing; future changes to post-on-failure behavior must preserve that invariant.
- Kernel-created mappings for doors, schedctl, and fasttraps must stay synchronized with address-space manager behavior. Missing notification would make tools believe valid client memory is unmapped or undefined.
- The syscall table is highly conditional. Build configurations with different Solaris/illumos feature macros can change which wrappers are present at particular syscall numbers.

## Unresolved Cross-Chunk References

- The chunk begins inside `PRE(sys_getpagesizes)`; its opening lines and register declarations are in the previous chunk.
- The definitions of `PRE`, `POST`, syscall argument macros, `SC2`/`SC3`, wrapper-entry macros, and most Valgrind syswrap helper macros are earlier in this file or shared syswrap headers.
- Door registry types and helpers (`OpenDoor`, `door_find_by_fd`, `door_find_by_proc`, `door_record_*`, and `nr_doors_recorded`) are used here but defined earlier in `syswrap-solaris.c`.
- Many wrappers referenced in `syscall_table[]` are defined before line 7533 or in generic/platform-specific files, including process, file, IPC, signal, mmap, stat, LWP, and 64-bit x86 Solaris wrappers.
- The exact Solaris VKI struct layouts and subcode numeric values are defined in Valgrind's Solaris VKI headers, not in this chunk.
- The behavior of `GENX_`, `GENXY`, `WRAPPER_ENTRY_X_`, `WRAPPER_ENTRY_XY`, `VG_SOLARIS_SYSNO_CLASS`, and `VG_SOLARIS_SYSNO_INDEX` is outside this chunk but determines final dispatch semantics.

