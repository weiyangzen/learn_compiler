# Research: sources/valgrind/include/vki/vki-freebsd.h

## Purpose

`vki-freebsd.h` is Valgrind's FreeBSD kernel-interface compatibility header. It recreates FreeBSD user/kernel ABI types, constants, ioctl encodings, and selected structs under the `VKI_` and `vki_` namespaces so Valgrind core and syscall wrappers can describe guest-visible kernel contracts without including native system headers directly everywhere.

The file is intentionally a copied-and-prefixed ABI mirror. It selects machine-type headers for `VGA_x86`, `VGA_amd64`, or `VGA_arm64`, pulls in a few host FreeBSD constants from system headers, then defines a large cross-section of process, filesystem, signal, socket, IPC, ptrace, memory, device, and CAM/SCSI interfaces.

## Important APIs and Data Structures

The header starts with FreeBSD scalar and POSIX type aliases: `vki_size_t`, `vki_ssize_t`, `vki_time_t`, `vki_off_t`, `vki_pid_t`, `vki_uid_t`, `vki_gid_t`, `vki_mode_t`, `vki_rlim_t`, `vki_socklen_t`, VM address/size types, and `vki_fd_set`. These are the base ABI types used by later syscall argument structures.

Core time and process structures include `struct vki_timespec`, `struct vki_itimerspec`, `struct vki_timeval`, `struct vki_timezone`, `struct vki_itimerval`, `struct vki_ntptimeval`, `struct vki_timex`, `struct vki_tms`, `struct vki_rusage`, `struct vki_rlimit`, `struct vki_ucontext`, `struct vki_utsname`, `struct vki_ps_strings`, and `struct vki_thr_param`.

Filesystem and descriptor ABI types include `struct vki_freebsd11_stat`, `struct vki_stat`, `struct vki_freebsd11_statfs`, `struct vki_statfs`, `struct vki_fid`, `struct vki_fhandle`, `struct vki_dirent`, `struct vki_spacectl_range`, `struct vki_kinfo_vmentry`, and `struct vki_kinfo_file`. The header preserves legacy FreeBSD 11 layouts next to newer layouts where syscall compatibility requires both.

Signal support is represented by `struct vki_sigaction`, `vki_stack_t`, `vki_sigval_t`, `vki_siginfo_t`, `struct vki_sigevent`, signal numbers, signal-action flags, and `si_code` values for `SIGILL`, `SIGFPE`, `SIGSEGV`, `SIGBUS`, `SIGTRAP`, and `SIGCHLD`.

Networking and socket definitions include `struct vki_iovec`, `struct vki_sockaddr`, `struct vki_msghdr`, `struct vki_cmsghdr`, control-message helpers such as `VKI_CMSG_FIRSTHDR`, `VKI_CMSG_NXTHDR`, and `VKI_CMSG_DATA`, address-family constants, `struct vki_sockaddr_in`, `struct vki_sockaddr_in6`, `struct vki_sockaddr_un`, `struct vki_sctp_sndrcvinfo`, interface request structures, and socket/ioctl constants such as `VKI_SIOCGIFCONF`, `VKI_SIOCGIFMEDIA`, and `VKI_SIOCGIFSTATUS`.

IPC and synchronization coverage includes `struct vki_ipc_perm`, `struct vki_semid_ds`, `struct vki_sembuf`, `union vki_semun`, `struct vki_msqid_ds`, `struct vki_msgbuf`, `struct vki_shmid_ds`, `struct vki_mq_attr`, `struct vki_umtx`, `struct vki_umutex`, `struct vki_ucond`, `struct vki_urwlock`, `struct vki_usem`, `struct vki_usem2`, `struct vki_umtx_time`, and `struct vki_umtx_robust_lists_params`.

Device and low-level control surfaces include FreeBSD ioctl construction/decode macros (`_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, `_VKI_IOWR`, `_VKI_IOC_*`), tty and file ioctls, BPF filter structs, ptrace request constants and structs, sysarch constants, module and linker structs, PCI config queries, ATA identify data, SCSI sense/inquiry data, CAM CCB structs, and `VKI_CAMIOCOMMAND`.

## Control Flow

This header has compile-time control flow rather than runtime behavior. Its first decision selects architecture-specific machine types from `vki-machine-types-*-freebsd.h`; after generic type aliases it includes the matching `vki-*-freebsd.h` architecture detail header.

Several later definitions branch on platform macros. `VKI_STAT_TIME_T_EXT` is enabled for `VGP_x86_freebsd` to adjust `struct vki_stat` timestamp extension fields. `vki_modspecific_t` stores long-sized module data differently on 32-bit and 64-bit FreeBSD targets. `vki_mode_t` is promoted to a 32-bit type on `VGP_arm64_freebsd` after stat structures are defined, matching arm64 syscall argument passing without changing on-disk/stat ABI layout.

The inline `__vki_cmsg_nxthdr` and `vki_cmsg_nxthdr` helpers provide the only functional logic. They advance through ancillary data by aligning `cmsg_len` and checking that the next header still fits within the control buffer.

## Dependencies

The file depends on Valgrind primitive integer and architecture definitions supplied by the selected FreeBSD machine headers and architecture headers. It also uses Valgrind-style scalar names such as `ULong`, `UInt`, `UShort`, and `Off64T`, which must be available from the surrounding Valgrind include context.

It directly includes a few FreeBSD system headers for constants or native struct names: `<sys/fcntl.h>` for open/fcntl constants, `<sys/param.h>` for `MAXPATHLEN`, `<netinet/tcp.h>` for `TCP_NODELAY`, `<netinet/in.h>` for `IPPROTO_TCP` and native address types used in `struct vki_jail`, and `<sys/sysctl.h>` for sysctl MIB constants.

Many declarations intentionally avoid pulling full kernel headers by using copied layouts, opaque pointers, fixed-size arrays, or compatibility structs.

## Integration Points

The main integration point is Valgrind's FreeBSD syscall wrapping layer. Syscall wrappers use these types to validate user memory, decode arguments, compute ioctl sizes and directions, synthesize guest signal frames, parse kernel-returned structs, and report errors with FreeBSD errno numbers.

The ioctl macros integrate with subsystem-specific syscall handlers for terminals, file descriptors, BPF, network interfaces, PCI, and CAM devices. The ptrace, procfs, ELF auxv, and register-related definitions integrate with process startup, debugging, core-note, and guest state management code.

Filesystem and process structures integrate with wrappers for stat-family syscalls, sysctl `KERN_PROC_*` queries, `getdirentries`, `fcntl`, resource limits, message queues, System V IPC, and shared memory. Socket structures integrate with send/receive wrappers and ancillary-data tracking.

## Risks

The largest risk is ABI drift. This header mirrors many FreeBSD kernel layouts by hand, and incorrect field order, width, padding, or conditional platform handling can make Valgrind validate the wrong memory ranges or corrupt guest-visible data.

FreeBSD version compatibility is especially sensitive around `stat`, `statfs`, `kevent`, `kinfo_file`, auxv entries, and syscall argument promotion. The file carries both old and new layouts in places; using the wrong one in wrappers can cause subtle cross-version failures.

The header closes `#ifndef VKI_FREEBSD_H` before later FreeBSD-specific sections, so consumers relying on include guards should be checked carefully. This appears intentional in the file as written, but it raises the risk of repeated definitions if included through unusual paths.

Some definitions are copied with local comments such as `QQQ`, `@todo`, or compatibility caveats, and a few use native FreeBSD header values rather than hard-coded prefixed constants. Those choices make host build environment and target ABI assumptions important.

## Test and Build Signals

Strong build signals are successful compilation for all supported FreeBSD targets: x86, amd64, and arm64. Because the header is architecture-conditional, a single-architecture build does not exercise every branch.

Useful runtime signals are syscall-wrapper tests covering stat/statfs, signal delivery and `siginfo_t`, socket control messages, ioctl decoding, ptrace, sysctl `KERN_PROC_VMMAP` and `KERN_PROC_FILEDESC`, shared memory, semaphores, and CAM/PCI device ioctl paths where available.

For maintenance changes, layout checks against the corresponding FreeBSD kernel/user headers are more important than unit-style logic tests. Any touched struct should be checked for `sizeof`, alignment, field offsets, and version-specific compatibility behavior.
