# Research: sources/valgrind/include/vki/vki-linux.h

## Purpose

`vki-linux.h` is Valgrind's common Linux kernel-interface header. It mirrors Linux UAPI/kernel structures, constants, ioctl encoders, and syscall-facing data layouts under `VKI_` and `vki_` names so Valgrind can reason about guest program syscalls without depending on libc headers. The file is intentionally not a glibc compatibility header; it carries kernel-side ABI definitions, with architecture-specific pieces split into POSIX-type headers and `vki-$ARCH-linux.h` headers.

## Important APIs and Data Structures

- Architecture dispatch includes `vki-posixtypes-*-linux.h` first and later `vki-*-linux.h` based on `VGA_x86`, `VGA_amd64`, `VGA_ppc32`, `VGA_ppc64be`, `VGA_ppc64le`, `VGA_arm`, `VGA_arm64`, `VGA_s390x`, `VGA_mips32`, `VGA_mips64`, `VGA_nanomips`, and `VGA_riscv64`.
- Compile-time helpers include `VKI_STATIC_ASSERT`, `_VKI_IOC_TYPECHECK`, `__user`, `__vki_packed`, fd-set macros, and architecture ioctl encoding hooks such as `_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, and `_VKI_IOWR`.
- Core scalar aliases include `vki_fd_set`, `vki_mode_t`, `vki_off_t`, `vki_pid_t`, `vki_uid_t`, `vki_gid_t`, `vki_loff_t`, `vki_size_t`, `vki_time_t`, `vki_clock_t`, fixed-width integer aliases, and endian-aware `VKI_PADDED`.
- Process, time, and signal structures include `vki_sysinfo`, `vki_timespec`, `vki_timeval`, `vki_timezone`, `vki_itimerspec`, `vki_itimerval`, `vki_timex`, `vki_tms`, `vki_utimbuf`, `vki_sched_param`, `vki_sched_attr`, `vki_siginfo_t`, and `vki_sigevent_t`.
- Socket and network data includes socketcall numbers, `vki_iovec`, `vki_sockaddr`, `vki_msghdr`, `vki_mmsghdr`, `vki_cmsghdr`, `vki_sockaddr_in`, `vki_sockaddr_in6`, `vki_sockaddr_un`, `vki_sockaddr_nl`, `vki_ifreq`, `vki_ifconf`, `vki_arpreq`, `vki_rtentry`, SCTP option enums, Bluetooth structures, and tun/vhost ioctl constants.
- Filesystem, IPC, and resource ABI definitions include `vki_rusage`, `vki_rlimit`, `vki_rlimit64`, ELF core note structures, `vki_ipc_perm`, semaphore/message/shared-memory structures, errno constants, wait flags, mmap/mremap/madvise constants, futex and robust-list structures, stat/statx/dirent/flock/sysctl/AIO payloads, mount and quota structures, and userfaultfd payloads.
- Device ioctl coverage is broad: RTC, ISDN, network sockios, parallel port, loop, block device, SCSI, CD-ROM, OSS sound, framebuffer, keyboard/VT, ALSA, perf, input, Android ashmem/binder/ION/sync, KVM, Xen, ethtool, V4L2/media, BPF, PPS/PTP, and newer interfaces such as `openat2`, `cachestat`, mount id/statmount, LSM contexts, and userfaultfd.

## Control Flow

The file has no runtime control flow beyond two inline control-message helpers, `__vki_cmsg_nxthdr` and `vki_cmsg_nxthdr`, which walk ancillary socket message headers using `VKI_CMSG_ALIGN` and bounds checks. The dominant control flow is preprocessor-driven: platform macros select arch-specific includes, `HAVE_ARCH_SIGINFO_T` lets MIPS-like architectures replace the generic `vki_siginfo_t`, endian macros select field ordering in padded structures, and Android platform macros enable ashmem/binder-specific definitions. `#error Unknown platform` and odd-byteorder checks make missing architecture configuration a compile-time failure.

## Dependencies

This header depends on the architecture POSIX type headers for `__vki_kernel_*` aliases, endian macros, and basic kernel scalar definitions. It then depends on the architecture `vki-$ARCH-linux.h` header for signal, mmap, fcntl, ioctl, stat, termios, ptrace, ELF register, and other platform-specific definitions. It also assumes Valgrind-side helper context such as `ASSUME_ALIGNED` and platform macros from the build configuration. Several structures deliberately use `void *`, flexible arrays, or size-only constants to avoid recursively importing large kernel headers.

## Integration Points

The main integration point is Valgrind's public/private VKI layer, which syscall wrappers and tools use to decode guest syscall arguments, validate memory ranges, interpret ioctl numbers, and model kernel ABI layouts. The file explicitly notes that syscall numbers are handled elsewhere by `pub_{core,tool}_vkiscnums.h`, while this header provides the shared payload and constant definitions. It also integrates tightly with every architecture-specific `vki-*-linux.h` file because the common header cannot compile until those files provide the architecture-specific type, signal, ioctl, and stat contracts.

## Risks

The central risk is ABI drift: copied kernel UAPI structs and constants must remain layout-compatible with the kernel versions Valgrind supports. Mistakes in packing, padding, endian-specific field order, ioctl size calculations, or word-size-dependent types can make Valgrind mark the wrong guest memory as read/written or mis-handle syscalls. The file also contains compatibility shortcuts, such as omitted members, void-pointer substitutions, fixed-size stand-ins, and comments noting uncertainty; these are pragmatic but risky when new syscall wrappers rely on omitted detail. The `#endif // __VKI_LINUX_H` appears before some later Linux UAPI additions, so maintainers must preserve intentional include-guard placement and avoid assuming everything after the guard is protected.

## Test and Build Signals

Useful build signals are successful compilation for every supported Linux architecture macro, especially MIPS and endian-sensitive 32-bit targets. Compile failures in `_VKI_IOC_TYPECHECK`, `VKI_STATIC_ASSERT`, missing `__vki_kernel_*` aliases, or unknown platform branches reveal integration breakage. Runtime or regression signals should come from Valgrind syscall/ioctl tests that exercise signal delivery, socket ancillary messages, stat/statx, futexes, AIO, ptrace, perf/BPF, V4L2/media, and newer interfaces such as `openat2`, `close_range`, `mount_setattr`-adjacent mount queries, quota, and userfaultfd.
