# Research: sources/valgrind/coregrind/m_aspacemgr/aspacemgr-common.c

## Purpose

This file contains address-space-manager support code shared by the platform implementations. It intentionally keeps aspacemgr mostly independent from the rest of Valgrind by providing local fatal/assert helpers, a small formatting bridge, raw syscall wrappers that do not update aspacemgr state, file metadata helpers, filename resolution, and Valgrind-owned stack allocation utilities.

## Important APIs/Data Structures

- Fatal and assert helpers: `ML_(am_exit)`, `ML_(am_barf)`, `ML_(am_barf_toolow)`, `ML_(am_assert_fail)`, and `ML_(am_getpid)`.
- Formatting: `ML_(am_sprintf)` via a local `VG_(debugLog_vprintf)` callback.
- Raw mapping syscalls: `VG_(am_do_mmap_NO_NOTIFY)`, `ML_(am_do_munmap_NO_NOTIFY)`, and, when available, `ML_(am_do_extend_mapping_NO_NOTIFY)` / `ML_(am_do_relocate_nooverlap_mapping_NO_NOTIFY)` for `mremap`.
- Raw file/syscall helpers: `ML_(am_open)`, `ML_(am_read)`, `ML_(am_close)`, `ML_(am_readlink)`, `ML_(am_fcntl)`, `ML_(am_lseek)`, `ML_(am_get_fd_d_i_m)`, and `ML_(am_resolve_filename)`.
- Stack APIs: `VG_(am_alloc_VgStack)`, `VG_(am_get_VgStack_unused_szB)`, and `VG_(am_valgrind_stack_low_addr)`.
- `struct _VgStack` is an opaque stack allocation header with a flexible-by-convention `bytes[1]` body.

The syscall wrappers return `SysRes` or simple integer status and rely on `VKI_*` constants and platform-specific syscall numbers. They are explicitly "NO_NOTIFY": they do not modify the segment table.

## Control Flow

Fatal helpers log through `VG_(debugLog)` and terminate through `VG_(exit_now)`. The local formatter routes characters into a caller-provided buffer, avoiding a dependency on full libc print code.

`VG_(am_do_mmap_NO_NOTIFY)` selects the correct syscall form by platform and architecture: Linux may use `mmap`, `mmap2`, or `__NR3264_mmap`; Darwin and FreeBSD normalize anonymous `fd == 0` to `-1`; Solaris selects `mmap` or `mmap64`. Similar conditional dispatch exists for `open`, `readlink`, `fcntl`, and file-stat collection.

`ML_(am_get_fd_d_i_m)` attempts to retrieve device, inode, and mode. Linux prefers `statx`, then `fstat64`, then `fstat`; Solaris uses `fstatat`; FreeBSD handles ABI-dependent stat layouts and truncates device values to match `KERN_PROC_VMMAP` comparisons.

`ML_(am_resolve_filename)` turns a file descriptor into a pathname using `/proc/self/fd` on Linux, `KERN_PROC_FILEDESC` sysctl data on FreeBSD, `F_GETPATH` on Darwin, and `/proc/self/path` on Solaris.

`VG_(am_alloc_VgStack)` maps anonymous Valgrind-owned memory through aspacemgr, protects low and high guard areas with raw `mprotect`, notifies aspacemgr of those protection changes, fills the active stack area with `0xDEADBEEF`, computes an aligned initial stack pointer, and sanity-checks the manager. On protection failure it unmaps the allocation without notification and returns `NULL`.

## Dependencies

The file includes only `priv_aspacemgr.h`, `pub_core_libcassert.h`, and `config.h`, reflecting the strong dependency boundary described in the source comment. It depends on low-level syscall dispatch (`VG_(do_syscall*)`), `SysRes` helpers, platform `VKI_*` definitions, debug logging, `VG_(exit_now)`, aspacemgr notification functions implemented elsewhere, and stack-size options such as `VG_(clo_valgrind_stacksize)`.

## Integration Points

Platform aspacemgr code calls these wrappers to perform kernel operations while keeping segment-table updates explicit and separate. Higher-level mapping functions in `aspacemgr-linux.c` typically call a `*_NO_NOTIFY` syscall wrapper and then add/update `NSegment` records only after success.

The stack allocator integrates Valgrind thread creation with aspacemgr by allocating Valgrind-owned anonymous space and then recording guard-page protections.

## Risks

- The `NO_NOTIFY` wrappers are dangerous if used without a matching segment-table update; the file warns that they must not be used casually.
- Platform syscall conditionals are fragile across kernel/ABI changes, especially for stat structures, `open` vs `openat`, and mmap argument conventions.
- FreeBSD filename resolution uses a large static file-descriptor buffer and aborts on sysctl failure.
- `ML_(am_sprintf)` is a narrow formatting bridge, not a general safe snprintf replacement with a buffer length.
- Stack allocation failure after partial protection relies on raw unmap plus sanity checking; missed notifications would desynchronize aspacemgr.

## Test/Build Signals

Build signals are mainly cross-platform: Linux 32/64-bit, ARM64/nanomips/riscv syscall variants, Darwin, FreeBSD pre/post stat ABI, and Solaris. Runtime tests should cover file descriptor metadata for regular files, deleted files, anonymous mappings, and platform filename resolution. Stack tests should verify guard areas are `PROT_NONE`, active stack fill accounting works, and `VG_(am_get_VgStack_unused_szB)` decreases after stack use.
