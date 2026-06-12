# Research: sources/valgrind/coregrind/m_syswrap/syswrap-linux.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b32691469295_0001: lines 1-7571
- chunk_1f9e5237915f_0002: lines 7572-14081
- chunk_cc759daa2964_0003: lines 14082-14910

## Synthesized Findings

### chunk_b32691469295_0001 lines 1-7571

# Chunk Research: chunk_b32691469295_0001

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-linux.c` lines 1-7571

## Scope

This chunk contains the opening half of Valgrind coregrind's Linux-specific syscall wrapper implementation. It starts with thread startup, clone/fork emulation, and the `PRE`/`POST` wrapper macro bindings, then covers many Linux syscall families through `lookup_dcookie` and the beginning of `PRE(sys_fcntl)`. The chunk ends mid-function at line 7571, so the rest of `sys_fcntl`, its post-hook, `sys_fcntl64`, `ioctl`, BPF, io_uring, pidfd, mount API, and other later wrappers are cross-chunk dependencies.

## Public And Internal APIs Defined Here

- Thread lifecycle entry points:
  - `thread_wrapper(Word tidW)` runs one Valgrind thread under the scheduler after acquiring the Big Lock, initializing LWP/threadgroup state, enabling tool error reporting, and emitting `VG_TRACK(pre_thread_first_insn, tid)`.
  - `run_a_thread_NORETURN(Word tidW)` runs a thread to completion, deregisters stack metadata, notifies tools of thread exit, invokes final shutdown for the last living thread, or exits the host LWP with architecture-specific inline assembly.
  - `ML_(start_thread_NORETURN)(void *arg)` is the host clone child entry that recovers `ThreadState->tid` and delegates to `run_a_thread_NORETURN`.
  - `ML_(allocstack)(ThreadId tid)` lazily allocates a Valgrind stack via `VG_(am_alloc_VgStack)` and records `valgrind_stack_base` and `valgrind_stack_init_SP`.
  - `VG_(main_thread_wrapper_NORETURN)(ThreadId tid)` allocates a real Valgrind stack for the main thread and switches to it via `ML_(call_on_new_stack_0_1)`.
- Clone/fork helpers:
  - `clone_new_thread(...)` invokes the architecture-specific `do_syscall_clone_*_linux` trampoline and writes the guest child return register to zero before host clone.
  - `setup_child(...)` copies VEX guest state and, on x86, delegates LDT/GDT setup to `ML_(x86_setup_LDT_GDT)`.
  - `setup_child_tls(ThreadId ctid, Addr tlsaddr)` implements per-architecture TLS state installation for `CLONE_SETTLS`.
  - `do_clone(...)` allocates a `ThreadState`, copies guest state and signal masks, registers the guessed client stack, notifies tools with `pre_thread_ll_create`, sets TLS, blocks signals around host clone, and cleans up on failure.
  - `ML_(do_fork_clone)(...)` uses `clone` as a fork/vfork implementation, rejects thread-style sharing flags, runs `VG_(do_atfork_*)`, blocks all signals during fork, and optionally sets the child guest stack.
- Syscall wrapper macro bindings:
  - `#define PRE(name) DEFN_PRE_TEMPLATE(linux, name)`
  - `#define POST(name) DEFN_POST_TEMPLATE(linux, name)`
- Shared wrapper helpers defined in this range include:
  - `pre_asciiz_str` for bounded task names such as `PR_SET_NAME`.
  - `pre_read_timespec64` and `pre_read_itimerspec64`.
  - `futex_pre_helper` / `futex_post_helper`.
  - `pselect6_pre_helper`, `blocking_syscall_sigmask_pre`, `blocking_syscall_sigmask_post`, `ppoll_pre_helper`, `ppoll_post_helper`.
  - `epoll_post_helper`.
  - `linux_kernel_2_6_22`.
  - `common_pre_io_getevents` / `common_post_sys_io_events`.
  - `common_pre_quotactl_p4_check` / `common_post_quotactl_p4_check`.
  - SysV IPC helpers `ML_(linux_PRE_sys_msgsnd)`, `ML_(linux_PRE_sys_msgrcv)`, `ML_(linux_POST_sys_msgrcv)`, `ML_(linux_PRE_sys_msgctl)`, `ML_(linux_POST_sys_msgctl)`.
  - `deref_Addr` and `semctl_cmd_has_4args` under `__NR_ipc`.
  - Vector I/O helpers `handle_pre_sys_preadv`, `handle_post_sys_preadv`, and `handle_sys_pwritev`.

## Syscall Families Covered

- Process and thread control: `clone`, `exit_group`, `gettid`, `set_tid_address`, `tkill`, `tgkill`, `prctl`, `personality`, `unshare`, `setns`, `membarrier`, `mseal`.
- Mount and filesystem administration: `mount`, `mount_setattr`, `oldumount`, `umount`, `pivot_root`, `swapon`, `swapoff`, `syncfs`, `sysfs`, `statmount`, `listmount`, `file_getattr`, `file_setattr`, `statx`, `utime`, `lseek`, `readahead`.
- UID/GID and capabilities: 16-bit and normal `setfsuid`, `setfsgid`, `setresuid`, `getresuid`, `setresgid`, `getresgid`, legacy uid/gid/group calls, `capget`, `capset`, `chown16`, `fchown16`.
- Time and timers: `adjtimex`, `clock_adjtime`, `clock_settime`, `clock_gettime`, `clock_getres`, `clock_nanosleep`, 64-bit time variants, POSIX timers, `timerfd_create/gettime/settime` and 64-bit variants.
- Blocking multiplexers and synchronization: `futex`, `futex_time64`, `futex_waitv`, robust-list calls, `pselect6`, `pselect6_time64`, `ppoll`, `ppoll_time64`, `epoll_create`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`, `epoll_pwait2`.
- File descriptors and file-like producers: `eventfd`, `eventfd2`, `fanotify_init/mark`, `inotify_init/init1/add_watch/rm_watch`, `mq_open` and related POSIX message queue calls, `memfd_create`, `memfd_secret`, `perf_event_open`, `pipe`, `pipe2`, `dup3`, `openat`, `open_by_handle_at`.
- Extended attributes and attributes: `setxattr`, `lsetxattr`, `fsetxattr`, `getxattr`, `lgetxattr`, `fgetxattr`, `listxattr`, `llistxattr`, `flistxattr`, removals, `cachestat`, `fchmodat`, `fchmodat2`, `faccessat`, `faccessat2`.
- Scheduling and resource/accounting: `prlimit64`, `fallocate`, `fadvise64`, `sched_*`, `quotactl`, `quotactl_fd`, `waitid`, `sync_file_range`, `sync_file_range2`, `getcpu`, `move_pages`, `getrandom`, memory policy calls.
- Signals: legacy `sigpending`, `sigprocmask`, `sigaction` on selected 32-bit platforms, `signalfd`, `signalfd4`, `rt_sigaction`, `rt_sigprocmask`, `rt_sigpending`, `rt_sigtimedwait`, `rt_sigtimedwait_time64`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo`, `rt_sigsuspend`.
- SysV IPC and sockets: direct sem/msg/shm wrappers plus multiplexed `sys_ipc` where available; direct socket wrappers plus multiplexed `sys_socketcall` where available.
- Vector and process vector I/O: `preadv`, `preadv2`, `pwritev`, `pwritev2`, `process_vm_readv`, `process_vm_writev`, `sendmmsg`, `recvmmsg`, `recvmmsg_time64`.
- Key/module/splice/profiling: `request_key`, `add_key`, many `keyctl` operations, `ioprio_set/get`, `init_module`, `finit_module`, `delete_module`, `splice`, `tee`, `vmsplice`, and `lookup_dcookie`.

## Control Flow And Emulation Patterns

- Most wrappers follow Valgrind's `PRE`/`POST` split: `PRE` declares register reads with `PRE_REG_READ*`, validates or marks client memory with `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_MEM_RASCIIZ`, may set scheduler flags, and sometimes fails early with `SET_STATUS_Failure`. `POST` marks kernel-written memory with `POST_MEM_WRITE` and records descriptor side effects.
- Some wrappers fully or partially emulate syscall behavior rather than letting the kernel path handle it:
  - `PRE(sys_clone)` classifies clone flags into Valgrind-supported thread creation, vfork/fork, or unsupported general clone. Thread creation is serviced by `do_clone`; fork/vfork is serviced by `ML_(do_fork_clone)`.
  - `PRE(sys_exit_group)` marks every thread in the caller's Valgrind threadgroup for exit, nukes/reaps other threads, sets the caller's exit reason, and returns success without requiring a real kernel `exit_group`.
  - `PRE(sys_prlimit64)` virtualizes `RLIMIT_NOFILE`, `RLIMIT_DATA`, and `RLIMIT_STACK` for the current process, updating Valgrind globals rather than directly trusting host limits.
  - `PRE(sys_io_destroy)` performs the syscall inside the pre-hook because it must compute and notify the unmap size while the AIO ring is still readable.
  - Signal wrappers call Valgrind signal machinery such as `VG_(do_sys_sigprocmask)` and `VG_(do_sys_sigaction)` to keep internal signal state coherent.
  - `PRE(sys_openat)` substitutes Valgrind-created fake files for `/proc/self/cmdline` and `/proc/self/auxv`, rewrites `/proc/self/exe` to `VG_(resolved_exename)`, and prevents opening the client executable for writing.
  - `PRE(sys_readlinkat)` synthesizes `/proc/self/exe` results from `VG_(resolved_exename)` when applicable.
- Blocking and scheduling control is explicit. Many wrappers set `SfMayBlock`; signal-sensitive blocking calls set `SfPostOnFail` so temporary sanitized signal masks can be freed even on failure; signal-delivery-related calls use `SfPollAfter`; successful thread clone asks for `SfYieldAfter`.
- Architecture-specific branches are central in thread exit, clone, TLS setup, clone argument ordering, 32-bit split 64-bit arguments, and presence of legacy signal/IPCs.

## State Mutated Or Observed

- Thread state:
  - `ThreadState.status`, `err_disablement_level`, `os_state.lwpid`, `os_state.threadgroup`, `os_state.parent`, `os_state.exitcode`, `thread_name`, `sig_mask`, `tmp_sig_mask`, `client_stack_szB`, and architecture VEX registers are directly read or written.
  - `VG_(threads)` is iterated in `exit_group` and modified for exit codes.
  - Stack state is stored in `os_state.valgrind_stack_base`, `valgrind_stack_init_SP`, and `stk_id`.
- Valgrind-global process state:
  - `VG_(fd_soft_limit)`, `VG_(fd_hard_limit)`, `VG_(client_rlimit_data)`, `VG_(client_rlimit_stack)`, `VG_(resolved_exename)`, `VG_(cl_cmdline_fd)`, `VG_(cl_auxv_fd)`, tracing flags, verbosity flags, and file descriptor tracking options.
  - `linux_kernel_2_6_22` caches a static kernel-version probe result.
- Guest-visible memory annotations dominate wrapper side effects. The chunk carefully distinguishes memory read by the kernel, memory written by the kernel, optional null pointers, structure fields only conditionally read by the kernel, and variable-sized arrays whose sizes are syscall arguments or embedded structure fields.
- Descriptor state is validated through `ML_(fd_allowed)` / `ML_(fd_at_check_allowed)` and recorded through `ML_(record_fd_open_nameless)`, `ML_(record_fd_open_named)`, or `ML_(record_fd_open_with_given_name)` after successful fd-creating syscalls.
- Address-space state is updated for AIO ring mapping/unmapping, SysV shared memory attach/detach, and memory sealing validation.

## Dependencies

- Core Valgrind subsystems included at the top provide assertions, scheduler, thread state, signal management, address-space management, malloc/free, debug logging, syscall plumbing, tool callbacks, client state, stacks, fd tracking, and translation invalidation.
- Private syswrap headers provide generic syscall helpers and Linux-specific helper declarations used heavily here.
- Kernel ABI definitions come from `pub_core_vki.h` and `pub_core_vkiscnums.h`; the code relies on many `VKI_*` constants and `struct vki_*` layouts.
- Architecture-specific clone trampolines and syscall result constructors are external dependencies: `do_syscall_clone_x86_linux`, `do_syscall_clone_amd64_linux`, ppc, s390x, arm, arm64, mips, nanomips, and riscv64 variants plus `VG_(mk_SysRes_*_linux)`.
- Generic wrappers in other source files are reused for sockets, SysV IPC, shared memory, semaphores, vector socket messages, and fd/path checking, for example `ML_(generic_PRE_sys_sendmsg)`, `ML_(generic_POST_sys_accept)`, `ML_(generic_PRE_sys_shmat)`, and `ML_(linux_PRE_sys_setsockopt)`.
- Signal internals from `m_signals` are required for `VG_(sanitize_client_sigmask)`, `VG_(do_sys_sigprocmask)`, `VG_(do_sys_sigaction)`, `ML_(client_signal_OK)`, and `ML_(do_sigkill)`.
- Tool notification dependency: `VG_TRACK` events are used for thread creation, first instruction, thread exit, mmap/unmap effects, and shared-memory effects.

## Risks And Edge Cases

- Thread teardown uses inline assembly per architecture to mark `ThreadState.status = VgTs_Empty` and immediately issue the host `exit` syscall without touching the Valgrind stack afterward. Any architecture port must preserve this race-avoidance invariant.
- `do_clone` emits `pre_thread_ll_create` before host clone success, then emits `pre_thread_ll_exit` on failure. Tools must tolerate this create-then-immediate-exit sequence.
- General `clone` remains intentionally unsupported unless flags match Valgrind's thread, fork, or vfork patterns. Unknown clone combinations terminate via `VG_(unimplemented)`.
- Several wrappers read client structure fields after only partial `safe_to_deref` checks. This mirrors existing Valgrind style but makes field-size and ordering mistakes high-impact.
- `PRE(sys_mount_setattr)` appears to describe arguments as `(dirfd, pathname, flags, attr, size)` but calls `PRE_MEM_READ("mount(attr)", ARG5, ARG6)`, which is suspicious for a five-argument syscall because the attr pointer is printed/read as `ARG4` and size as `ARG5`.
- `PRE(sys_ppoll_time64)` calls `ppoll_pre_helper(..., False)` instead of `True`, so the 64-bit timeout path is not selected in this chunk.
- `PRE(sys_semtimedop_time64)` labels `ARG1`/`ARG2` as the sembuf pointer and count in `PRE_MEM_READ("semtimedop_time64(sops)", ARG1, ARG2 * sizeof(...))`, but the printed/register-declared syscall shape has `ARG1` as `semid`, `ARG2` as `sops`, and `ARG3` as `nsoops`; this looks inconsistent with the non-time64 helper.
- `POST(sys_getrandom)` marks the entire requested byte count as written, not the returned `RES` byte count. If short reads are possible, this can over-mark initialized memory.
- `POST(sys_statx)` always marks `ARG5` written, even the pre-hook explicitly allows the Rust probe case where filename and buffer are both null. The post path relies on syscall success/failure control from the wrapper engine.
- Some modern LSM and mount wrappers use embedded size fields and direct pointer dereferences; incorrect kernel ABI assumptions or bad-client-pointer handling could cause false positives or Valgrind faults.
- `POST(sys_vmsplice)` marks every iovec buffer written when reading from a pipe-like fd without capping by `RES`, potentially over-marking on partial transfers.
- The chunk uses many `POST_newFd_RES` paths that close and fail with `EMFILE` if Valgrind policy disallows the new fd. Callers observe Valgrind's fd policy rather than raw kernel success.
- Path wrappers that print `%s` or compare strings after limited pointer checks depend on `safe_to_deref(..., 1)` or `PRE_MEM_RASCIIZ`; malformed unterminated paths can exercise slow or kernel-error paths.
- The `sys_fcntl` wrapper is incomplete in this chunk, so conclusions about its fd checks, lock-structure memory handling, and post-fd tracking require the next chunk.

## Unresolved Cross-Chunk References

- `PRE(sys_fcntl)` begins at line 7544 and is cut off at line 7571. Its remaining switch arms, fd validation, memory annotations, and the corresponding `POST(sys_fcntl)` are outside this chunk.
- Later wrappers not covered here include `sys_fcntl64`, `sys_ioctl`, BPF helpers, `copy_file_range`, pkey wrappers, io_uring wrappers, `execveat`, `close_range`, `openat2`, pidfd wrappers, new mount API wrappers, `userfaultfd`, and final Linux syscall table integration.
- The generic helper implementations called here are not defined in this chunk. Any merged per-file report should connect these calls to `priv_syswrap-generic.h`, `syswrap-generic.c`, Linux socket option helpers, and architecture-specific syscall trampoline files.
- The exact definitions of `SyscallArgLayout`, `SyscallArgs`, `SyscallStatus`, `ARG*`/`SARG*` macros, `PRE_MEM_*`, `POST_MEM_*`, and wrapper dispatch behavior are external to this chunk.
- Constants and structures from `vki` headers determine several variable-size memory checks; validating newer syscalls such as `statmount`, `listmount`, `lsm_*`, `cachestat`, and `mseal` requires checking those ABI definitions outside this chunk.


### chunk_1f9e5237915f_0002 lines 7572-14081

# Chunk Research: chunk_1f9e5237915f_0002

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-linux.c`
Line range: 7572-14081

## Scope

This chunk starts inside `PRE(sys_fcntl)` and ends at the first cases of `POST(sys_bpf)`. It covers the tail of `fcntl`, all of `fcntl64`, the full Linux `ioctl` pre/post wrappers, socket option and mmsg helper functions, small ptrace/kcmp helpers, and most of the eBPF pre-wrapper.

## APIs Covered

- `PRE(sys_fcntl)` tail and `POST(sys_fcntl)`: validates lock-owner commands, fd duplication, `F_GETOWN_EX`, `F_GETLK`, OFD lock variants, and arch-specific 64-bit flock commands.
- `PRE(sys_fcntl64)` and `POST(sys_fcntl64)`: 32-bit-oriented `fcntl64` variant with similar fd, lock, owner, and duplicate-fd handling.
- `PRE(sys_ioctl)` and `POST(sys_ioctl)`: very large request dispatcher for terminal, socket/network, ethtool, tun/tap, sound, RTC, loop/block/scsi/cdrom/framebuffer/parallel/console/VT/USB/I2C/wireless/Android ashmem/binder/Bluetooth/DRM/KVM/Xen/Lustre/V4L2/media/serial/perf/PPS/PTP/userfaultfd/procmap/input-event ioctls.
- `ML_(linux_PRE_sys_getsockopt)` / `ML_(linux_POST_sys_getsockopt)`: validates `getsockopt` output buffers and special SCTP address-list buffers.
- `ML_(linux_PRE_sys_setsockopt)`: validates `setsockopt` input buffers, with special `SOL_SOCKET/SO_ATTACH_FILTER` handling to avoid padding false positives while checking pointed-to BPF filter instructions.
- `ML_(linux_PRE_sys_recvmmsg)` / `ML_(linux_POST_sys_recvmmsg)`: loops over `mmsghdr` arrays and delegates message header checks to generic recvmsg helpers.
- `ML_(linux_PRE_sys_sendmmsg)` / `ML_(linux_POST_sys_sendmmsg)`: loops over `mmsghdr` arrays and delegates sendmsg checks.
- `ML_(linux_POST_traceme)`: records `ThreadState::ptrace = VKI_PT_PTRACED`.
- `ML_(linux_PRE_getregset)`, `ML_(linux_PRE_setregset)`, `ML_(linux_POST_getregset)`: ptrace regset iovec validation and output marking.
- `PRE(sys_kcmp)`: varies register-read arity by `KCMP_*` comparison type.
- `bpf_map_get_sizes`, `bpf_obj_get_info_size`: helper functions that parse `/proc/<pid>/fdinfo/<fd>` to infer eBPF key/value or object-info sizes.
- `PRE(sys_bpf)`: handles many eBPF commands up through `BPF_MAP_FREEZE`.
- `POST(sys_bpf)` begins at line 14072 but this chunk only includes its local declarations and first two case labels.

## Control Flow

`fcntl`/`fcntl64` use `switch (ARG2)` to classify commands by whether `ARG3` is ignored, scalar, a `flock` pointer, or a `vki_f_owner_ex` pointer. Blocking lock commands set `SfMayBlock`. All commands except `F_GETFD` are checked through `ML_(fd_allowed)`, while `F_GETFD` only blocks Valgrind-reserved descriptors and descriptors past `fd_soft_limit` to avoid unwanted bad-fd warnings.

`POST(sys_fcntl)` and `POST(sys_fcntl64)` mark duplicate fd results with `POST_newFd_RES`, close results outside Valgrind's fd policy, and record open fds when `VG_(clo_track_fds)` is enabled. They also mark output fields for owner and lock queries.

`PRE(sys_ioctl)` first marks the syscall as maybe blocking and truncates `ARG2` to `UInt`. It has an early switch for requests that do not use `ARG3`; all others go through a second, massive request-specific switch. Each case records register usage and then describes user memory as read, written, or both using `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_FIELD_READ`, `PRE_FIELD_WRITE`, and `PRE_MEM_RASCIIZ`. Unknown requests fall back to event-ioctl variable-length handling or `ML_(PRE_unknown_ioctl)`.

`POST(sys_ioctl)` allows either success or the special failed `DRM_IOCTL_VERSION` path. It first handles Android GPU kernel-variant quirks, then mirrors the request dispatcher to mark actual kernel outputs defined with `POST_MEM_WRITE` or `POST_FIELD_WRITE`. Unknown requests fall back to event-ioctl return-size handling or `ML_(POST_unknown_ioctl)`.

Socket helper functions are array/buffer walkers. `recvmmsg` and `sendmmsg` iterate over `arg3` messages, build diagnostic names with `VG_(sprintf)`, and call generic recvmsg/sendmsg helpers for each element. `getsockopt` uses shared buffer-and-length helpers and adds SCTP address-array handling.

`PRE(sys_bpf)` switches on command `ARG1`, validates the visible fields of `union vki_bpf_attr`, checks referenced fds with `ML_(fd_allowed)` when the command depends on fd ownership, and uses `/proc` fdinfo helpers for dynamic map key/value and info-struct sizes.

## State and Side Effects

- `*flags` is updated with `SfMayBlock` for `ioctl` and blocking `fcntl` locks.
- `*flags` is updated with `SfPostOnFail` for `DRM_IOCTL_VERSION` so a temporary allocation is freed even if the syscall fails.
- `ARG2` is normalized to `UInt` in `sys_ioctl`.
- `ARG3` is rewritten for `DRM_IOCTL_VERSION`: pre-handler copies the user `vki_drm_version` into `struct vg_drm_version_info`, passes the kernel a private copy, then post-handler restores the original pointer, copies data back, and frees the temporary allocation.
- File descriptor state is updated for `fcntl` fd duplication, `SYNC_IOC_MERGE`, some DRM fd-producing ioctls, and bpf fd validation paths.
- DRM GEM mmap ioctls notify core/tool memory mapping state through `ML_(notify_core_and_tool_of_mmap)` after validating returned client addresses.
- `ML_(linux_POST_traceme)` mutates thread ptrace state.
- BPF helper functions open/read `/proc/<pid>/fdinfo/<fd>` using Valgrind wrappers to infer runtime object sizes.

## Dependencies

This chunk depends heavily on Valgrind syscall-wrapper infrastructure: `PRE/POST`, `ARGn`, `RES`, `SUCCESS`, `FAILURE`, `PRINT`, `PRE_REG_READ*`, `PRE_MEM_*`, `POST_MEM_WRITE`, `PRE_FIELD_*`, `POST_FIELD_WRITE`, `SET_STATUS_Failure`, `SfMayBlock`, and `SfPostOnFail`.

It uses many Linux ABI mirror types and constants under the `vki_`/`VKI_` namespace, including terminal, network, ALSA/OSS, USB, I2C, DRM, KVM, Xen, V4L2, media, PTP, PPS, userfaultfd, procmap, and BPF structures. Architecture and platform conditionals include `VGP_x86_linux`, `VGP_mips64_linux`, Android variants, and `ENABLE_XEN`.

It also depends on helper APIs outside this chunk: `ML_(fd_allowed)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(PRE_unknown_ioctl)`, `ML_(POST_unknown_ioctl)`, `ML_(buf_and_len_pre_check)`, `ML_(buf_and_len_post_check)`, `ML_(generic_PRE_sys_recvmsg)`, `ML_(generic_POST_sys_recvmsg)`, `ML_(generic_PRE_sys_sendmsg)`, `ML_(safe_to_deref)`, `ML_(valid_client_addr)`, `pre_asciiz_str`, and `container_of`.

## Risks and Notes

- The chunk begins mid-`PRE(sys_fcntl)`, so the earlier `fcntl` command groups are outside this report.
- `PRE(sys_fcntl64)` has no visible default warning/failure case in this chunk, unlike `PRE(sys_fcntl)`.
- `POST(sys_fcntl)` uses `PRE_FIELD_WRITE` in the `F_GETLK64` post path, which looks inconsistent with surrounding `POST_FIELD_WRITE` usage.
- `PRE(sys_ioctl)` directly dereferences many user-provided structures to discover nested pointers, lengths, or modes. Some cases guard with `ARG3` or `ML_(safe_to_deref)`, but many do not, which makes correctness depend on wrapper macro behavior and prior checks.
- `SYNC_IOC_FILE_INFO` pre-handling computes nested fence-info size with `sizeof(sizeof(struct vki_sync_fence_info))`, which appears suspicious because it sizes a `sizeof` expression rather than the structure.
- Several comments acknowledge incomplete or blunt handling, including Android GPU ioctl post-painting, CDROM ioctl argument uncertainty, SIOCGIFCONF TODOs, and media link arrays whose target size cannot be inferred.
- `VKI_DRM_IOCTL_I915_GEM_MMAP` reads `"flags"` from `&data->size` with `sizeof(data->flags)`, which looks like a field-address typo.
- `VKI_DRM_IOCTL_GET_UNIQUE` post-handling writes `sizeof(data->unique_len)` bytes at `data->unique`, while pre-handling used `data->unique_len`; that mismatch may under-mark the actual output buffer.
- Some post paths use kernel-modified lengths or counts without the same upper bounds used in pre paths, for example PTP sample arrays and V4L2 plane/control loops.
- `bpf_map_get_sizes` and `bpf_obj_get_info_size` return early on read failure without closing `proc_fd`, which is a small descriptor-leak risk in wrapper-side helper logic.
- `PRE(sys_bpf)` validates command-specific fields rather than the full `union vki_bpf_attr`; this avoids padding false positives but requires each new BPF command to be modeled explicitly.

## Unresolved Cross-Chunk References

- The start of `PRE(sys_fcntl)` is before line 7572, so complete `fcntl` command classification requires the previous chunk.
- `POST(sys_bpf)` continues after line 14081, so the final eBPF output marking, fd tracking, and command coverage are unresolved in this chunk.
- Syscall table entries and higher-level socketcall/direct-syscall call sites for the socket helpers are outside this range, though `rg` shows callers earlier in the same file.
- Exact ABI layouts and many `VKI_*` request values come from headers outside this chunk.
- Unknown ioctl behavior is delegated to `ML_(PRE_unknown_ioctl)` and `ML_(POST_unknown_ioctl)`, whose implementations are outside this chunk.


### chunk_cc759daa2964_0003 lines 14082-14910

# Chunk Research: chunk_cc759daa2964_0003

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-linux.c`
Line range: 14082-14910

## Scope

This chunk is the final section of the Linux syscall wrapper source. It begins inside `POST(sys_bpf)`, then defines wrappers for newer Linux syscalls and compatibility cases: `copy_file_range`, protection keys, `io_pgetevents`, `pkey_mprotect`, `io_uring_*`, `execveat`, `close_range`, `openat2`, `pidfd_*`, mount API syscalls, `userfaultfd`, and `ustat`. It ends by undefining the `PRE` and `POST` macros, closing the `VGO_linux` conditional, and closing the file.

The code is syscall-interposition logic, not the syscall implementations themselves. Its main jobs are to describe register and memory accesses to Valgrind tools, block or emulate selected calls, rewrite selected arguments, track file descriptors, and notify core/tool state after successful syscalls.

## APIs And Wrappers

- `POST(sys_bpf)` handles post-call memory writes and returned file descriptors for eBPF commands. It marks output fields for get-next-id, map lookup, map next-key, program load/test-run/query, object info, BTF load, task fd query, and lookup-and-delete. Commands returning fds use `POST_newFd_RES`, `ML_(fd_allowed)`, `VG_(close)`, `SET_STATUS_Failure(VKI_EMFILE)`, and `ML_(record_fd_open_nameless)`.
- `PRE(sys_copy_file_range)` validates source and destination fds with `ML_(fd_allowed)` and marks optional `off_in`/`off_out` pointers as read.
- `PRE(sys_pkey_alloc)`, `PRE(sys_pkey_free)`, and `PRE/POST(sys_pkey_mprotect)` implement Valgrind's no-protection-key policy. Allocation always fails with `ENOSPC` unless flags are nonzero, free always fails with `EINVAL`, and `pkey_mprotect` only delegates to normal mprotect handling for pkey `-1`.
- `PRE/POST(sys_io_pgetevents)` delegate to shared AIO helpers, adding the extra signal-set argument used by `io_pgetevents`.
- `PRE/POST(sys_io_uring_setup)`, `PRE/POST(sys_io_uring_enter)`, and `PRE/POST(sys_io_uring_register)` describe io_uring argument memory, fd results, and blocking-syscall sigmask handling.
- `PRE(sys_execveat)` implements path resolution, flag validation, dirfd validation, `AT_EMPTY_PATH` handling, and `AT_SYMLINK_NOFOLLOW` checks before delegating to generic execve handling with `EXECVEAT`.
- `PRE/POST(sys_close_range)` executes the host `close_range` syscall directly from the pre-wrapper and updates Valgrind fd tracking after success.
- `PRE/POST(sys_openat2)` validates `open_how`, prevents writes to the running client executable where possible, handles Valgrind-provided `/proc/self/cmdline` and `/proc/self/auxv` fake files, rewrites `/proc/self/exe` opens to `VG_(resolved_exename)`, and records opened fds by name.
- `PRE/POST(sys_pidfd_open)` and `PRE/POST(sys_pidfd_getfd)` trace pidfd syscalls and track returned fds.
- `PRE/POST(sys_open_tree)`, `PRE(sys_move_mount)`, `PRE/POST(sys_fsopen)`, `PRE/POST(sys_fsmount)`, `PRE(sys_fsconfig)`, and `PRE/POST(sys_fspick)` cover Linux's newer mount API. They mostly validate path strings, relative-dir fds, and returned fds.
- `PRE/POST(sys_userfaultfd)` tracks returned userfaultfd descriptors.
- `PRE/POST(sys_ustat)` marks the `struct vki_ustat` output buffer.

## Control Flow

Most wrappers follow Valgrind's normal pre/post pattern:

1. `PRE` wrappers print syscall traces when enabled and call `PRE_REG_READ*` to describe scalar register inputs.
2. They use `PRE_MEM_READ`, `PRE_MEM_WRITE`, or `PRE_MEM_RASCIIZ` for pointed-to buffers that the real kernel will read or write.
3. They may reject impossible or unsupported cases by setting `status` through `SET_STATUS_Failure`, or complete a syscall themselves by setting `SET_STATUS_from_SysRes`.
4. `POST` wrappers run only after successful syscalls unless the pre-wrapper requested `SfPostOnFail`; they mark actual written memory with `POST_MEM_WRITE` and update fd tracking for returned or closed descriptors.

There are several notable control-flow deviations:

- `POST(sys_bpf)` is a large switch on `ARG1`, the bpf command. Some cases have no post-work, some mark output memory, and fd-returning cases perform fd admission and tracking. Map lookup cases call `bpf_map_get_sizes` again because the pre-wrapper has no local state channel into the post-wrapper.
- `PRE(sys_pkey_alloc)` and `PRE(sys_pkey_free)` never allow the real syscall to execute successfully. This makes protection keys appear unsupported under Valgrind.
- `PRE(sys_pkey_mprotect)` either rejects non-`-1` pkeys or rewrites normalized mprotect arguments after `handle_sys_mprotect`; `POST(sys_pkey_mprotect)` always notifies core/tool state for the final address, length, and protection.
- `PRE(sys_io_uring_enter)` marks the call may-block and requests post handling on failure so `blocking_syscall_sigmask_post` can free any temporary sanitized sigmask.
- `PRE(sys_execveat)` returns early for unsupported syscall numbers, invalid path pointers, bad dirfds, invalid flags, and symlink/no-follow errors. On the path that reaches `handle_pre_sys_execve`, control may not return if exec succeeds; if it returns, the wrapper frees any allocated absolute path.
- `PRE(sys_close_range)` directly performs `VG_(do_syscall3)(__NR_close_range, ...)` instead of letting the generic syscall path do it. When debug logging is active and the requested range includes stderr, it splits the close into ranges that preserve fd 2 unless only fd 2 was requested.
- `PRE(sys_openat2)` has several special exits: writes to the client executable fail with `ETXTBSY`; `/proc/self/cmdline` and `/proc/self/auxv` are served by duping Valgrind-created fake fds; `/proc/self/exe` may be rewritten to `VG_(resolved_exename)` before the real syscall.

## State And Data Effects

- Memory-definedness state is updated through `PRE_MEM_*` and `POST_MEM_WRITE` for syscall arguments and outputs. Important output buffers include bpf attr fields, AIO event arrays, io_uring parameter offsets, exec path strings, `ustat` buffers, and several mount/open path strings.
- File descriptor tracking is updated for fd-returning syscalls through `ML_(record_fd_open_nameless)` or `ML_(record_fd_open_with_given_name)` when `VG_(clo_track_fds)` is enabled. Admission is checked with `ML_(fd_allowed)`; disallowed result fds are closed and converted to `EMFILE`.
- `close_range` mutates fd tracking in bulk. If the requested range reaches or exceeds `VG_(fd_hard_limit)`, `ML_(record_fd_close_range)` closes tracked fds from the start point without iterating to `~0U`; otherwise the post-wrapper records individual fd closes.
- Protection-key state is intentionally absent. Since `pkey_alloc` cannot succeed, every non-`-1` pkey is considered invalid in `pkey_mprotect`.
- `pkey_mprotect` changes core/tool memory protection state by calling `ML_(notify_core_and_tool_of_mprotect)` after a successful syscall.
- `io_uring_enter` may allocate a temporary sanitized signal mask in the pre-wrapper and stores its pointer back into `ARG5`; the post-wrapper frees that temporary pointer.
- `execveat` may allocate `abs_path` with `VG_(malloc)` to combine a resolved dirfd path and relative filename; it frees that buffer only if exec did not replace the process.
- `openat2` may rewrite `ARG2` from a client-provided `/proc/self/exe` path to `VG_(resolved_exename)`, which affects both the actual syscall path and the name recorded in the post-wrapper.

## Dependencies

- Wrapper macros and syscall state: `PRE`, `POST`, `ARG*`, `SARG*`, `RES`, `SUCCESS`, `status`, `flags`, `PRINT`, `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_MEM_RASCIIZ`, `POST_MEM_WRITE`, `POST_newFd_RES`, `SET_STATUS_Failure`, `SET_STATUS_Success`, and `SET_STATUS_from_SysRes`.
- Valgrind fd helpers: `ML_(fd_allowed)`, `ML_(fd_at_check_allowed)`, `ML_(record_fd_open_nameless)`, `ML_(record_fd_open_with_given_name)`, `ML_(record_fd_close)`, and `ML_(record_fd_close_range)`.
- Valgrind core functions and globals: `VG_(close)`, `VG_(dup)`, `VG_(lseek)`, `VG_(do_syscall3)`, `VG_(mk_SysRes_Success)`, `VG_(debugLog_getLevel)`, `VG_(clo_track_fds)`, `VG_(fd_hard_limit)`, `VG_(log_output_sink)`, `VG_(xml_output_sink)`, `VG_(cl_cmdline_fd)`, `VG_(cl_auxv_fd)`, `VG_(resolved_exename)`, `VG_(resolve_filename)`, `VG_(realpath)`, `VG_(stat)`, `VG_(getpid)`, `VG_(malloc)`, `VG_(free)`, and string helpers.
- Shared helpers outside this chunk: `bpf_map_get_sizes`, `common_pre_io_getevents`, `common_post_sys_io_events`, `blocking_syscall_sigmask_pre`, `blocking_syscall_sigmask_post`, `handle_sys_mprotect`, `ML_(notify_core_and_tool_of_mprotect)`, and `handle_pre_sys_execve`.
- Linux/VKI ABI definitions: bpf command constants and `union vki_bpf_attr`, `struct vki_open_how`, `struct vki_io_uring_params`, io_uring registration constants, `struct vki_iovec`, `struct vki__aio_sigset`, `struct vki_ustat`, `VKI_AT_FDCWD`, `VKI_AT_EMPTY_PATH`, `VKI_AT_SYMLINK_NOFOLLOW`, `VKI_CLOSE_RANGE_CLOEXEC`, `VKI_RESOLVE_IN_ROOT`, `VKI_RESOLVE_NO_MAGICLINKS`, `VKI_O_WRONLY`, `VKI_O_RDWR`, and errno constants.
- The chunk also depends on platform conditional state: `__NR_execveat` may be absent, and the final `#endif` shows the entire range is inside `defined(VGO_linux)`.

## Risks And Invariants

- The line range starts mid-function. The visible `POST(sys_bpf)` logic depends on the preceding `PRE(sys_bpf)` checks, local bpf helper declarations, and bpf command coverage outside this chunk.
- `bpf_map_get_sizes` parses `/proc/<pid>/fdinfo/<fd>` and can fail. If it fails in post-handling, Valgrind will not mark the returned bpf value or key memory as written, even though the kernel may have written it.
- `POST(sys_bpf)` marks `attr->test.data_out` using `attr->test.data_size_out` after the syscall. This matches kernel output sizing, but it relies on the attr struct being safely dereferenceable and consistent after the call.
- `BPF_PROG_LOAD` marks `log_buf` written if any of `log_level`, `log_size`, or `log_buf` is nonzero; `BPF_BTF_LOAD` only checks `btf_log_level` in post. This asymmetry may be intentional kernel behavior or a coverage gap.
- `copy_file_range` checks both fds with `fd_allowed`, but the diagnostic string for `ARG3` says `copy_file_range(fd_in)` instead of `fd_out`.
- Protection-key wrappers deliberately diverge from kernels with pkey support. This is an invariant for Valgrind compatibility, not a syscall fidelity bug.
- `PRE(sys_io_uring_setup)` reads only up to `offsetof(struct vki_io_uring_params, sq_off)` before the syscall, while `POST` marks the sq/cq offset block. Fields after that offset are not described here unless other chunks or kernel behavior covers them.
- `PRE(sys_io_uring_register)` handles only a subset of registration opcodes and does not validate the ring fd. Newer io_uring opcodes may need additional memory descriptions.
- `PRE(sys_execveat)` returns early without freeing `abs_path` in some branches after possible allocation is avoided by ordering today. Future edits that allocate earlier could introduce leaks on early returns.
- `AT_SYMLINK_NOFOLLOW` is implemented with `VG_(stat)`, then checks `VKI_S_ISLNK(statbuf.mode)`. If `VG_(stat)` follows symlinks like POSIX `stat`, this may not reliably identify a symlink path; cross-checking against intended Valgrind behavior is needed before changing it.
- `close_range` assumes Valgrind's log and XML output fds are above `fd_hard_limit` or disabled. The assertions enforce that internal fds are not accidentally closed by client requests.
- `POST(sys_close_range)` records closes based on original `ARG1` and adjusted `last`. It skips fd 2 when debug logging is active, mirroring the split close behavior in `PRE`.
- `openat2` client-executable write prevention is explicitly incomplete for some `RESOLVE_*` combinations. The comment notes possible wrong errno for cases such as `RESOLVE_NO_XDEV` and `RESOLVE_BENEATH`.
- `openat2` unconditionally marks `how` as `sizeof(struct vki_open_how)` even though `ARG4` is the caller-provided size and may be smaller. This is a deliberate simplification but can over-describe reads for older or invalid ABI sizes.
- `PRE(sys_pidfd_open)` only prints and does not call `PRE_REG_READ*`, unlike most wrappers. If intentional, it relies on syscall table metadata or other machinery; otherwise it is a missing argument-read declaration.
- `fsconfig` uses `PRE_REG_READ5` but prints `SARG6` for the fifth logical syscall argument. This may reflect architecture argument numbering context or may be a typo worth checking against neighboring chunks and syscall table wiring.
- The mount API wrappers validate names and fds but generally do not validate all flag values or command-specific payload shapes. `fsconfig` even notes that value checking by `FSCONFIG_*` command is not implemented.

## Unresolved Cross-Chunk References

- The beginning of `POST(sys_bpf)` and all of `PRE(sys_bpf)` are before line 14082. Whole-file research must merge this post-switch with the earlier bpf command validation and helper definitions.
- `bpf_obj_get_info_size`, `bpf_map_get_sizes`, and the rest of bpf fdinfo parsing are defined in the preceding bpf wrapper section and are only referenced here.
- The generic syscall registration table that maps Linux syscall numbers to these wrappers is outside this line range, so this chunk alone cannot prove which architectures use each wrapper.
- `handle_pre_sys_execve` is defined in generic syswrap code and contains the actual argv/envp validation, tracing, child setup, and exec handoff. This chunk only prepares the `execveat` path and flags.
- `handle_sys_mprotect` and `ML_(notify_core_and_tool_of_mprotect)` live outside the chunk and define the full address-space invariants for `pkey_mprotect`.
- `ML_(fd_at_check_allowed)` and fd tracking helpers live in generic syswrap code; this chunk only shows their Linux call sites.
- `FUSE_COMPATIBLE_MAY_BLOCK` is a macro from `priv_types_n_macros.h`; this chunk shows uses in `close_range` and `ustat` but not the sim-hint policy itself.
- The file ends immediately after this chunk, but broader behavior depends on headers, VKI ABI definitions, platform syscall tables, and neighboring architecture-specific wrappers.

