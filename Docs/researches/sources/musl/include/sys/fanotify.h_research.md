# Research: sources/musl/include/sys/fanotify.h

## Purpose
This header provides musl's public Linux fanotify filesystem event notification ABI. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `fanotify`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: `fanotify_init`, `fanotify_mark`.
- Public macros/constants include: `_FANOTIFY_H`, `FAN_ACCESS`, `FAN_MODIFY`, `FAN_ATTRIB`, `FAN_CLOSE_WRITE`, `FAN_CLOSE_NOWRITE`, `FAN_OPEN`, `FAN_MOVED_FROM`, `FAN_MOVED_TO`, `FAN_CREATE`, `FAN_DELETE`, `FAN_DELETE_SELF`, `FAN_MOVE_SELF`, `FAN_OPEN_EXEC`, `FAN_Q_OVERFLOW`, `FAN_OPEN_PERM`, `FAN_ACCESS_PERM`, `FAN_OPEN_EXEC_PERM`, `FAN_DIR_MODIFY`, `FAN_EVENT_ON_CHILD`, `FAN_ONDIR`, `FAN_CLOSE`, `FAN_MOVE`, `FAN_CLOEXEC`, and 40 more.
- Structured types referenced or declared here: `fanotify_event_metadata`, `fanotify_event_info_header`, `fanotify_event_info_fid`, `fanotify_response`.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.
Notable conditional gates include `#ifdef __cplusplus`, so available names can change with feature-test or language-mode settings.

## Dependencies
- Direct includes: `<sys/statfs.h>`.
- ABI-sensitive dependencies are delegated to `<sys/statfs.h>`, letting architecture ports supply numeric constants or layouts.

## Integration Points
- User programs include `sources/musl/include/sys/fanotify.h` directly or indirectly through a higher-level POSIX header to compile against musl's Linux fanotify filesystem event notification ABI.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
