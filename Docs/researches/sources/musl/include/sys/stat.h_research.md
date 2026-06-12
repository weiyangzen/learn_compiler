# Research: sources/musl/include/sys/stat.h

## Purpose
This header provides musl's public file status structures and chmod/mkdir/stat declarations. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `stat`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `stat`, `fstat`, `lstat`, `fstatat`, `chmod`, `fchmod`, `fchmodat`, `umask`, `mkdir`, `mkfifo`, `mkdirat`, `mkfifoat`, `mknod`, `mknodat`, `futimens`, `utimensat`, `lchmod`, `statx`.
- Public macros/constants include: `__NEED_dev_t`, `__NEED_ino_t`, `__NEED_mode_t`, `__NEED_nlink_t`, `__NEED_uid_t`, `__NEED_gid_t`, `__NEED_off_t`, `__NEED_time_t`, `__NEED_blksize_t`, `__NEED_blkcnt_t`, `__NEED_struct_timespec`, `__NEED_int64_t`, `__NEED_uint64_t`, `__NEED_uint32_t`, `__NEED_uint16_t`, `st_atime`, `st_mtime`, `st_ctime`, `S_IFMT`, `S_IFDIR`, `S_IFCHR`, `S_IFBLK`, `S_IFREG`, `S_IFIFO`, and 71 more.
- Structured types referenced or declared here: `stat`, `timespec`, `statx_timestamp`, `statx`.
- The header requests shared musl scalar types through `__NEED_dev_t`, `__NEED_ino_t`, `__NEED_mode_t`, `__NEED_nlink_t`, `__NEED_uid_t`, `__NEED_gid_t`, `__NEED_off_t`, `__NEED_time_t`, `__NEED_blksize_t`, `__NEED_blkcnt_t`, `__NEED_struct_timespec`, `__NEED_int64_t`, `__NEED_uint64_t`, `__NEED_uint32_t`, `__NEED_uint16_t` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef _GNU_SOURCE`, `#if defined(_GNU_SOURCE)`, `#if defined(_GNU_SOURCE) || defined(_BSD_SOURCE)`, `#ifdef __cplusplus`, `#if _REDIR_TIME64`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`, `<bits/stat.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, `<bits/stat.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/stat.h` directly or indirectly through a higher-level POSIX header to compile against musl's file status structures and chmod/mkdir/stat declarations.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
