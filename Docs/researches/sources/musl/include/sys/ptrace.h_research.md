# Research: sources/musl/include/sys/ptrace.h

## Purpose
This header provides musl's public Linux ptrace request constants and prototype. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `ptrace`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `ptrace`.
- Public macros/constants include: `_SYS_PTRACE_H`, `PTRACE_TRACEME`, `PT_TRACE_ME`, `PTRACE_PEEKTEXT`, `PTRACE_PEEKDATA`, `PTRACE_PEEKUSER`, `PTRACE_POKETEXT`, `PTRACE_POKEDATA`, `PTRACE_POKEUSER`, `PTRACE_CONT`, `PTRACE_KILL`, `PTRACE_SINGLESTEP`, `PTRACE_GETREGS`, `PTRACE_SETREGS`, `PTRACE_GETFPREGS`, `PTRACE_SETFPREGS`, `PTRACE_ATTACH`, `PTRACE_DETACH`, `PTRACE_GETFPXREGS`, `PTRACE_SETFPXREGS`, `PTRACE_SYSCALL`, `PTRACE_SETOPTIONS`, `PTRACE_GETEVENTMSG`, `PTRACE_GETSIGINFO`, and 59 more.
- Structured types referenced or declared here: `__ptrace_peeksiginfo_args`, `__ptrace_seccomp_metadata`, `__ptrace_syscall_info`, `__ptrace_rseq_configuration`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<stdint.h>`, `<bits/ptrace.h>`.
- ABI-sensitive dependencies are delegated to `<bits/ptrace.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/ptrace.h` directly or indirectly through a higher-level POSIX header to compile against musl's Linux ptrace request constants and prototype.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
