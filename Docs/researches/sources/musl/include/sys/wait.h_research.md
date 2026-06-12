# Research: sources/musl/include/sys/wait.h

## Purpose
This header provides musl's public process wait status API wrapper. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `wait`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `wait`, `waitpid`, `waitid`, `wait3`, `wait4`.
- Public macros/constants include: `__NEED_pid_t`, `__NEED_id_t`, `WNOHANG`, `WUNTRACED`, `WSTOPPED`, `WEXITED`, `WCONTINUED`, `WNOWAIT`, `WEXITSTATUS(s)`, `WTERMSIG(s)`, `WSTOPSIG(s)`, `WCOREDUMP(s)`, `WIFEXITED(s)`, `WIFSTOPPED(s)`, `WIFSIGNALED(s)`, `WIFCONTINUED(s)`.
- Structured types referenced or declared here: `rusage`.
- The header requests shared musl scalar types through `__NEED_pid_t`, `__NEED_id_t` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#if defined(_GNU_SOURCE)`, `#if defined(_GNU_SOURCE) || defined(_BSD_SOURCE)`, `#ifdef __cplusplus`, `#if _REDIR_TIME64`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<bits/alltypes.h>`, `<signal.h>`, `<sys/resource.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, `<sys/resource.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/wait.h` directly or indirectly through a higher-level POSIX header to compile against musl's process wait status API wrapper.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.
- This is a compatibility wrapper around the non-`sys/` header; projects may include either spelling and see the same public contract.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
