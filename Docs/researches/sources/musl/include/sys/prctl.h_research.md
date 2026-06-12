# Research: sources/musl/include/sys/prctl.h

## Purpose
This header provides musl's public Linux process-control option declarations. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `prctl`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `prctl`.
- Public macros/constants include: `_SYS_PRCTL_H`, `PR_SET_PDEATHSIG`, `PR_GET_PDEATHSIG`, `PR_GET_DUMPABLE`, `PR_SET_DUMPABLE`, `PR_GET_UNALIGN`, `PR_SET_UNALIGN`, `PR_UNALIGN_NOPRINT`, `PR_UNALIGN_SIGBUS`, `PR_GET_KEEPCAPS`, `PR_SET_KEEPCAPS`, `PR_GET_FPEMU`, `PR_SET_FPEMU`, `PR_FPEMU_NOPRINT`, `PR_FPEMU_SIGFPE`, `PR_GET_FPEXC`, `PR_SET_FPEXC`, `PR_FP_EXC_SW_ENABLE`, `PR_FP_EXC_DIV`, `PR_FP_EXC_OVF`, `PR_FP_EXC_UND`, `PR_FP_EXC_RES`, `PR_FP_EXC_INV`, `PR_FP_EXC_DISABLED`, and 111 more.
- Structured types referenced or declared here: `prctl_mm_map`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<stdint.h>`.
- No architecture-specific `bits/` include was detected, so this file primarily defines portable constants/prototypes directly or forwards to a standard sibling header.

## Integration Points
- User programs include `sources/musl/include/sys/prctl.h` directly or indirectly through a higher-level POSIX header to compile against musl's Linux process-control option declarations.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
