# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/ntdll.h

Purpose: Supplies NT-native constants, status codes, object access masks, IOCTLs, enums, and structure declarations that Cygwin needs but cannot rely on from the bundled MinGW-w64 headers.

Important APIs/data structures: The header defines Cygwin-specific status values (`STATUS_THREAD_SIGNALED`, `STATUS_THREAD_CANCELED`, `STATUS_ILLEGAL_DLL_PSEUDO_RELOCATION`), pseudo handles (`NtCurrentProcess`, `NtCurrentThread`), file creation result constants, sparse granularity, device characteristics, registry query constants, working-set protection flags, heap flags, named-pipe FSCTL codes, and the Cygwin AF_UNIX socket reparse tag/GUID. It also starts the NT `FILE_INFORMATION_CLASS` enum and associated `FILE_*_INFORMATION` structures.

Control flow: No algorithms are implemented. The main control effect is compile-time normalization: Cygwin code can branch on NT statuses, file information classes, and feature flags independent of SDK version.

Dependencies: Includes `<w32api/ntstatus.h>` and relies on Windows/NT base types and macros such as `NTSTATUS`, `HANDLE`, `GUID`, `CTL_CODE`, and access-mask constants.

Integration points: Path, file, pipe, registry, virtual memory, socket, heap/debug, and process code include this header when using NT syscalls or NT-only structures. Reparse-point support and named-pipe impersonation depend on the declared constants.

Risks: Numeric constants must match Windows. Duplicating definitions before MinGW-w64 catches up risks drift, while removing them too early can break older SDK builds. Custom Cygwin statuses must not collide with real NT statuses used by system calls.

Test/build signals: Build signals are absence of duplicate/conflicting definitions across supported toolchains. Runtime signals include NT file open/create results, named-pipe FSCTL behavior, AF_UNIX reparse point recognition, transactional status classification, and correct interpretation of `FILE_INFORMATION_CLASS` buffers.
