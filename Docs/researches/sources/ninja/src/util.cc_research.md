# Research: sources/ninja/src/util.cc

## Purpose
This file implements Ninja's general utility layer: diagnostic printing, path canonicalization, shell/Windows argument escaping, file reads, close-on-exec handling, spelling suggestions, ANSI stripping, processor/load detection, working-directory lookup, truncation, atomic-ish content replacement, and platform-aware unlink.

## Important APIs/data structures
Public functions implement declarations from `util.h`: `Fatal`, `Warning`, `Error`, `Info`, `CanonicalizePath`, `GetShellEscapedString`, `GetWin32EscapedString`, `ReadFile`, `SetCloseOnExec`, `SpellcheckStringV`, `SpellcheckString`, `islatinalpha`, `StripAnsiEscapeCodes`, `GetProcessorCount`, `GetLoadAverage`, `GetWorkingDirectory`, `Truncate`, `ReplaceContent`, `platformAwareUnlink`, and Windows-only `GetLastErrorString`/`Win32Fatal`. Linux-specific helper structures parse `/proc/self/mountinfo` and `/proc/self/cgroup`.

## Control flow
Diagnostics format messages to stderr/stdout, with `Fatal` terminating the process. `CanonicalizePath` mutates a path buffer in place by removing `.` and resolvable `..` components, collapsing separators, preserving leading absolute components, and recording Windows backslash bits. Escaping helpers fast-path safe strings and quote only when needed. `GetProcessorCount` prefers cgroup CPU quotas and affinity masks before falling back to system processor counts. `GetLoadAverage` uses platform-specific APIs. `ReplaceContent` unlinks the destination, renames the new file, and reapplies uid/gid on POSIX when possible.

## Dependencies
The file depends on standard C/C++ headers, platform headers, `edit_distance.h`, and on Linux/GLIBC `string_piece_util.h` for cgroup parsing. Platform-specific dependencies include Win32 APIs, `sched_getaffinity`, `getloadavg`, `sysconf`, `sysctl`, FreeBSD cpuset, AIX perfstat, and filesystem calls.

## Integration points
Almost every Ninja subsystem can use these helpers. Path canonicalization is especially central to manifest parsing and graph node identity. Diagnostics and `Fatal` define process-wide error behavior. CPU and load helpers feed default parallelism and load limiting.

## Risks
`CanonicalizePath` is performance-critical and mutates buffers directly; subtle changes can affect graph identity and Windows slash tracking. Linux cgroup parsing assumes procfs formats and integer quota division, so fractional CPU quotas are rounded down. `ReplaceContent` unlinks before rename, which can briefly remove the destination if rename fails. Fatal utilities exit immediately and are not exception-safe.

## Test/build signals
`util_test.cc` covers path canonicalization, Windows slash tracking, escaping, and ANSI stripping. Additional build signals are platform compilation paths for Windows, Linux cgroups, FreeBSD affinity, AIX load average, and other conditional branches.
