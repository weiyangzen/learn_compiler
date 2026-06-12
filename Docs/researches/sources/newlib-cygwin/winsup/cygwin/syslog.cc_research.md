# Research: sources/newlib-cygwin/winsup/cygwin/syslog.cc

## Purpose

This file implements Cygwin's `openlog`, `syslog`, `vsyslog`, `closelog`, and `setlogmask`. It formats syslog messages, attempts delivery to `/dev/log`, and falls back to the Windows Event Log when no Cygwin syslog daemon is reachable.

## Important APIs and Data Structures

- `openlog(const char *ident, int logopt, int facility)` stores process-wide syslog identity, options, and default facility.
- `setlogmask(int maskpri)` updates and returns the process log mask.
- `syslog(int priority, const char *message, ...)` forwards varargs to `vsyslog`.
- `vsyslog(int priority, const char *message, va_list ap)` formats, filters, emits, and falls back.
- `closelog()` closes the cached syslog daemon socket.
- `pass_handler` performs two-pass formatted output: first measuring length with `/dev/null`, then writing into an allocated buffer.
- `syslog_globals` stores `process_ident`, `process_logopt`, `process_facility`, and `process_logmask`.
- `try_connect_guard`, `syslogd_inited`, and `syslogd_sock` coordinate and cache `/dev/log` connection state.

## Control Flow

`openlog` converts the ident string to wide characters, replaces the previous stored ident, and records options/facility without opening any output destination. `setlogmask` updates the mask unless called with zero.

`vsyslog` first filters messages by priority mask. It supplies `LOG_USER` as the default facility, substitutes `%m` with `strerror(errno)`, maps syslog priority to a Windows Event Log event type, then formats the final message in two passes. The formatted prefix may include ident and PID depending on `openlog` options, and `LOG_PERROR` mirrors the result to stderr.

Delivery first calls `try_connect_syslogd`, which serializes connection attempts with a `muto`, lazily initializes `/dev/log`, prefixes the syslog priority, and writes through `writev`. Stream socket failures trigger reconnect and retry. If `/dev/log` cannot be used, `vsyslog` registers a Windows Event Log source, converts the message to wide characters, reports it with the current user SID, and deregisters the source.

`connect_syslogd` resolves `_PATH_LOG` as an AF_LOCAL endpoint, opens either datagram or stream sockets, and for datagram sockets checks the UDP table to avoid treating an unlistened local datagram endpoint as present.

## Dependencies

- Cygwin socket wrappers: `cygwin_socket`, `cygwin_connect`, `get_inet_addr_local`, `writev`, and `close`.
- Cygwin synchronization: `muto` from `sync.h`.
- Cygwin conversion and buffers: `sys_mbstowcs_alloc`, `sys_mbstowcs`, `tmp_pathbuf`, `cygheap->user.sid`.
- Windows APIs: `GetUdpTable`, `RegisterEventSourceW`, `ReportEventW`, `DeregisterEventSource`.
- Standard/POSIX headers: `<syslog.h>`, `<sys/socket.h>`, `<sys/un.h>`, `<unistd.h>`, stdio and stdlib.

## Integration Points

The file integrates with Cygwin AF_LOCAL socket support by sending messages to `_PATH_LOG`, normally `/dev/log`, when a syslog daemon is available. It integrates with the Windows Event Log as the operating-system fallback and uses the process user's SID for reported events.

It also depends on the low-level `muto` implementation to guard process-wide cached socket state, and on Cygwin fd/socket wrappers rather than direct WinSock calls for POSIX-style behavior.

## Risks

- `syslog_globals` are process-global and only socket connection attempts are guarded; concurrent `openlog` or `setlogmask` calls can race with logging.
- `pass_handler` performs a two-pass varargs format. Reusing a `va_list` across passes is portability-sensitive unless the platform calling convention supports the pattern.
- `%m` substitution expands every literal `%m` before formatting, so format strings containing intended percent escapes need careful handling.
- `/dev/log` datagram detection relies on UDP table probing because AF_LOCAL datagram support historically mapped through UDP; this is explicitly marked as temporary.
- Windows Event Log fallback is functional but comments indicate event formatting is not ideal without registered message resources.

## Test and Build Signals

Tests should cover priority masking, default facility assignment, ident replacement, `LOG_PID`, `LOG_PERROR`, `%m` substitution, newline trimming, daemon delivery over stream and datagram `/dev/log`, reconnect after stream daemon restart, `closelog`, and Event Log fallback paths. Build signals include successful linkage with Cygwin socket wrappers, IP helper APIs, and Windows Event Log APIs.
