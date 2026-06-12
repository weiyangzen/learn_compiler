# Research: sources/musl/include/sys/inotify.h

## Purpose
This header provides musl's public Linux inotify filesystem event ABI. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `inotify`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `inotify_init`, `inotify_init1`, `inotify_add_watch`, `inotify_rm_watch`.
- Public macros/constants include: `_SYS_INOTIFY_H`, `IN_CLOEXEC`, `IN_NONBLOCK`, `IN_ACCESS`, `IN_MODIFY`, `IN_ATTRIB`, `IN_CLOSE_WRITE`, `IN_CLOSE_NOWRITE`, `IN_CLOSE`, `IN_OPEN`, `IN_MOVED_FROM`, `IN_MOVED_TO`, `IN_MOVE`, `IN_CREATE`, `IN_DELETE`, `IN_DELETE_SELF`, `IN_MOVE_SELF`, `IN_ALL_EVENTS`, `IN_UNMOUNT`, `IN_Q_OVERFLOW`, `IN_IGNORED`, `IN_ONLYDIR`, `IN_DONT_FOLLOW`, `IN_EXCL_UNLINK`, and 4 more.
- Structured types referenced or declared here: `inotify_event`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<stdint.h>`, `<fcntl.h>`.
- No architecture-specific `bits/` include was detected, so this file primarily defines portable constants/prototypes directly or forwards to a standard sibling header.

## Integration Points
- User programs include `sources/musl/include/sys/inotify.h` directly or indirectly through a higher-level POSIX header to compile against musl's Linux inotify filesystem event ABI.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
