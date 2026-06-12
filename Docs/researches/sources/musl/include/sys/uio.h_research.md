# Research: sources/musl/include/sys/uio.h

## Purpose
This header provides musl's public scatter/gather I/O vector API. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `uio`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `readv`, `writev`, `preadv`, `pwritev`, `process_vm_writev`, `process_vm_readv`, `preadv2`, `pwritev2`.
- Public macros/constants include: `_SYS_UIO_H`, `__NEED_size_t`, `__NEED_ssize_t`, `__NEED_struct_iovec`, `__NEED_off_t`, `__NEED_pid_t`, `UIO_MAXIOV`, `preadv64`, `pwritev64`, `off64_t`, `RWF_HIPRI`, `RWF_DSYNC`, `RWF_SYNC`, `RWF_NOWAIT`, `RWF_APPEND`, `RWF_NOAPPEND`.
- Structured types referenced or declared here: `iovec`.
- The header requests shared musl scalar types through `__NEED_size_t`, `__NEED_ssize_t`, `__NEED_struct_iovec`, `__NEED_off_t`, `__NEED_pid_t` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef _GNU_SOURCE`, `#if defined(_GNU_SOURCE)`, `#if defined(_GNU_SOURCE) || defined(_BSD_SOURCE)`, `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/uio.h` directly or indirectly through a higher-level POSIX header to compile against musl's scatter/gather I/O vector API.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
