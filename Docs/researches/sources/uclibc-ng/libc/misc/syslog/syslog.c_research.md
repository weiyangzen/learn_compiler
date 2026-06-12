# Research: sources/uclibc-ng/libc/misc/syslog/syslog.c

## Purpose

`syslog.c` implements the BSD/POSIX syslog client API for writing formatted log records to the local syslog daemon, stderr, or console fallback.

## Important APIs and Data Structures

Important APIs are `openlog`, `syslog`, `BSD-visible vsyslog through strong_alias`, `closelog`, `and setlogmask. Important state includes global LogTag`, `LogFile`, `connected`, `LogStat`, `LogFacility`, `LogMask`, `static SyslogAddr targeting _PATH_LOG`, `and the mylock` uClibc mutex.

## Control Flow

`openlog` records ident/options/facility and optionally connects. `openlog_intern` opens an AF_UNIX datagram socket, falls back to stream on connect failure, sets close-on-exec and nonblocking behavior around connect, then installs a send timeout. `syslog` wraps `__vsyslog`, which validates priority bits, checks the mask, formats a `<pri>timestamp tag[pid]: message` record into a 1024-byte buffer, marks truncation, optionally writes to stderr, sends the NUL-terminated record with `MSG_NOSIGNAL`, retries on `EINTR`, reopens on `ECONNRESET`, and falls back to `_PATH_CONSOLE` when requested. `closelog` closes and resets defaults; `setlogmask` swaps the mask.

## Dependencies

It depends on sockets, file control, signals, time, stdio formatting, errno, `_PATH_LOG`, `_PATH_CONSOLE`, syslog priority/facility macros, and uClibc mutex primitives.

## Integration Points

This file integrates libc applications with the system logger through `/dev/log`. It also exposes hidden `syslog` for internal libc use and honors configuration from `Makefile.in` through `UCLIBC_HAS_SYSLOG`.

## Risks

Risks include fixed-size message formatting, partial-send loops, daemon restart races, and global mutable state. `setlogmask` updates `LogMask` without active locking in this file, so concurrent callers can observe races. The console fallback can block if the console blocks.

## Test/Build Signals

Build signals are successful compilation with socket and mutex support. Tests should cover `LOG_PERROR`, `LOG_PID`, `invalid priority bits`, `mask filtering`, `unavailable /dev/log`, `daemon restart`, `long-message truncation`, `and closelog` reset behavior.
