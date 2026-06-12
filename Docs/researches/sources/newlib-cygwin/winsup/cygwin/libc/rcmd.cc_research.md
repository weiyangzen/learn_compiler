# Research: sources/newlib-cygwin/winsup/cygwin/libc/rcmd.cc

## Purpose

`rcmd.cc` implements legacy BSD remote-command and trust-checking routines for Cygwin, adapted to Cygwin socket wrappers and IPv4/IPv6 address handling.

## Important APIs/Data Structures

Public C symbols include `cygwin_rcmd_af`, `cygwin_rcmd`, `cygwin_rresvport_af`, `cygwin_rresvport`, `iruserok_sa`, `iruserok`, and `ruserok`. Internal helpers are `__ivaliduser_sa` and `__icheckhost`. Global compatibility state includes `__check_rhosts_file`, `__rcmd_errstr`, and a `paddr` buffer.

## Control Flow

`cygwin_rcmd_af` resolves the remote host, opens a reserved local port, retries refused connections with exponential backoff, optionally establishes a second reserved-port channel for stderr, writes local user, remote user, and command strings, and waits for a one-byte success marker. `iruserok_sa` checks `/etc/hosts.equiv` and then a user's `.rhosts` with ownership and mode checks. `__ivaliduser_sa` parses allow and deny entries, including netgroup syntax stubs on Cygwin, and `__icheckhost` compares numeric resolved addresses.

## Dependencies

Dependencies include Cygwin network wrappers, `wininet.h`, `cygwin/in6.h`, password database APIs, file status APIs, signals, reserved-port binding, `getaddrinfo`, `getnameinfo`, and standard I/O.

## Integration Points

This file exposes compatibility routines used by old rsh/rlogin-style consumers. It integrates with Cygwin's socket layer instead of direct Winsock or POSIX socket calls.

## Risks

Risks are significant because the protocol is legacy and trust-based: reserved ports, `.rhosts`, DNS lookups, netgroup stubs, and plaintext command setup all carry security assumptions. Socket cleanup around the secondary channel and signal-mask restoration are also sensitive.

## Test/Build Signals

Build signals are successful C++ compilation with Cygwin networking declarations. Tests should focus on unit-level parsing and failure paths: reserved-port errors, refused retries, bad auxiliary ports, `.rhosts` mode rejection, positive and negative host/user rules, IPv4-mapped IPv6 comparison, and errno/error text behavior.
