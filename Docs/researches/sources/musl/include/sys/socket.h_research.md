# Research: sources/musl/include/sys/socket.h

## Purpose
This header provides musl's public socket address, msghdr, ancillary data, and socket API declarations. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `socket`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `sendmmsg`, `recvmmsg`, `socket`, `socketpair`, `shutdown`, `bind`, `connect`, `listen`, `accept`, `accept4`, `getsockname`, `getpeername`, `send`, `recv`, `sendto`, `recvfrom`, `sendmsg`, `recvmsg`, and 3 more.
- Public macros/constants include: `__NEED_socklen_t`, `__NEED_sa_family_t`, `__NEED_size_t`, `__NEED_ssize_t`, `__NEED_uid_t`, `__NEED_pid_t`, `__NEED_gid_t`, `__NEED_struct_iovec`, `SHUT_RD`, `SHUT_WR`, `SHUT_RDWR`, `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_RAW`, `SOCK_RDM`, `SOCK_SEQPACKET`, `SOCK_DCCP`, `SOCK_PACKET`, `SOCK_CLOEXEC`, `SOCK_NONBLOCK`, `PF_UNSPEC`, `PF_LOCAL`, `PF_UNIX`, `PF_FILE`, and 224 more.
- Structured types referenced or declared here: `msghdr`, `iovec`, `cmsghdr`, `ucred`, `mmsghdr`, `timespec`, `linger`, `sockaddr`, `sockaddr_storage`.
- The header requests shared musl scalar types through `__NEED_socklen_t`, `__NEED_sa_family_t`, `__NEED_size_t`, `__NEED_ssize_t`, `__NEED_uid_t`, `__NEED_pid_t`, `__NEED_gid_t`, `__NEED_struct_iovec` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef _GNU_SOURCE`, `#ifdef __cplusplus`, `#if __LONG_MAX`, `#if _REDIR_TIME64`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`, `<bits/socket.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, `<bits/socket.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/socket.h` directly or indirectly through a higher-level POSIX header to compile against musl's socket address, msghdr, ancillary data, and socket API declarations.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
