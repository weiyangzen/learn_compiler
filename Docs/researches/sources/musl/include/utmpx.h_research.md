# Research: sources/musl/include/utmpx.h

## Purpose
This header provides musl's public utmpx login record API declarations. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `utmpx`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `endutxent`, `getutxent`, `getutxid`, `getutxline`, `pututxline`, `setutxent`, `updwtmpx`, `utmpxname`.
- Public macros/constants include: `_UTMPX_H`, `__NEED_pid_t`, `__NEED_time_t`, `__NEED_suseconds_t`, `__NEED_struct_timeval`, `e_exit`, `e_termination`, `EMPTY`, `RUN_LVL`, `BOOT_TIME`, `NEW_TIME`, `OLD_TIME`, `INIT_PROCESS`, `LOGIN_PROCESS`, `USER_PROCESS`, `DEAD_PROCESS`.
- Structured types referenced or declared here: `utmpx`, `timeval`.
- The header requests shared musl scalar types through `__NEED_pid_t`, `__NEED_time_t`, `__NEED_suseconds_t`, `__NEED_struct_timeval` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/utmpx.h` directly or indirectly through a higher-level POSIX header to compile against musl's utmpx login record API declarations.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
