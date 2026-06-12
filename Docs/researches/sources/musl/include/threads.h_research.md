# Research: sources/musl/include/threads.h

## Purpose
This header provides musl's public C11 threads API declarations over musl pthread internals. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `threads`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `thrd_create`, `thrd_exit`, `thrd_detach`, `thrd_join`, `thrd_sleep`, `thrd_yield`, `thrd_current`, `thrd_equal`, `call_once`, `mtx_init`, `mtx_destroy`, `mtx_lock`, `mtx_timedlock`, `mtx_trylock`, `mtx_unlock`, `cnd_init`, and 9 more.
- Public macros/constants include: `_THREADS_H`, `thread_local`, `__NEED_cnd_t`, `__NEED_mtx_t`, `TSS_DTOR_ITERATIONS`, `ONCE_FLAG_INIT`, `thrd_equal(A,`.
- Structured types referenced or declared here: `__pthread`, `timespec`, `thrd_t`, `once_flag`, `tss_t`.
- The header requests shared musl scalar types through `__NEED_cnd_t`, `__NEED_mtx_t` before including `<bits/alltypes.h>`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, `#if _REDIR_TIME64`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<features.h>`, `<time.h>`, `<bits/alltypes.h>`.
- ABI-sensitive dependencies are delegated to `<bits/alltypes.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/threads.h` directly or indirectly through a higher-level POSIX header to compile against musl's C11 threads API declarations over musl pthread internals.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
