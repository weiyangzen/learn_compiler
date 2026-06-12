# Research: sources/musl/include/sys/membarrier.h

## Purpose
This header provides musl's public Linux membarrier command and flag ABI. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `membarrier`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `membarrier`.
- Public macros/constants include: `_SYS_MEMBARRIER_H`, `MEMBARRIER_CMD_QUERY`, `MEMBARRIER_CMD_GLOBAL`, `MEMBARRIER_CMD_GLOBAL_EXPEDITED`, `MEMBARRIER_CMD_REGISTER_GLOBAL_EXPEDITED`, `MEMBARRIER_CMD_PRIVATE_EXPEDITED`, `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED`, `MEMBARRIER_CMD_PRIVATE_EXPEDITED_SYNC_CORE`, `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED_SYNC_CORE`, `MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ`, `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED_RSEQ`, `MEMBARRIER_CMD_SHARED`, `MEMBARRIER_CMD_FLAG_CPU`.
- Structured types referenced or declared here: none detected in this file.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.

## Dependencies
- Direct includes: none detected in this file.
- No architecture-specific `bits/` include was detected, so this file primarily defines portable constants/prototypes directly or forwards to a standard sibling header.

## Integration Points
- User programs include `sources/musl/include/sys/membarrier.h` directly or indirectly through a higher-level POSIX header to compile against musl's Linux membarrier command and flag ABI.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
