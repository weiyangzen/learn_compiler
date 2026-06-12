# Research: sources/musl/include/termios.h

## Purpose
This header provides musl's public terminal I/O control API wrapper. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `termios`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `cfgetospeed`, `cfgetispeed`, `cfsetospeed`, `cfsetispeed`, `tcgetattr`, `tcsetattr`, `tcgetwinsize`, `tcsetwinsize`, `tcsendbreak`, `tcdrain`, `tcflush`, `tcflow`, `tcgetsid`, `cfmakeraw`, `cfsetspeed`.
- Public macros/constants include: `__NEED_pid_t`, `__NEED_struct_winsize`, `NCCS`.
- Structured types referenced or declared here: `termios`, `winsize`, `cc_t`, `speed_t`, `tcflag_t`.
- The header requests shared musl scalar types through `__NEED_pid_t`, `__NEED_struct_winsize` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#if defined(_GNU_SOURCE)`, `#if defined(_GNU_SOURCE) || defined(_BSD_SOURCE)`, `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`, `<bits/termios.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, `<bits/termios.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/termios.h` directly or indirectly through a higher-level POSIX header to compile against musl's terminal I/O control API wrapper.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
