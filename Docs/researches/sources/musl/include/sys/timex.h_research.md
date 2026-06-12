# Research: sources/musl/include/sys/timex.h

## Purpose
This header provides musl's public kernel time adjustment structures and flags. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `timex`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `adjtimex`, `clock_adjtime`.
- Public macros/constants include: `_SYS_TIMEX_H`, `__NEED_clockid_t`, `ADJ_OFFSET`, `ADJ_FREQUENCY`, `ADJ_MAXERROR`, `ADJ_ESTERROR`, `ADJ_STATUS`, `ADJ_TIMECONST`, `ADJ_TAI`, `ADJ_SETOFFSET`, `ADJ_MICRO`, `ADJ_NANO`, `ADJ_TICK`, `ADJ_OFFSET_SINGLESHOT`, `ADJ_OFFSET_SS_READ`, `MOD_OFFSET`, `MOD_FREQUENCY`, `MOD_MAXERROR`, `MOD_ESTERROR`, `MOD_STATUS`, `MOD_TIMECONST`, `MOD_CLKB`, `MOD_CLKA`, `MOD_TAI`, and 27 more.
- Structured types referenced or declared here: `ntptimeval`, `timeval`, `timex`.
- The header requests shared musl scalar types through `__NEED_clockid_t` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, `#if _REDIR_TIME64`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<bits/alltypes.h>`, `<sys/time.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, `<sys/time.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/timex.h` directly or indirectly through a higher-level POSIX header to compile against musl's kernel time adjustment structures and flags.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
