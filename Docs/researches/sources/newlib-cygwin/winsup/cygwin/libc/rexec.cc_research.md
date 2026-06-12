# Research: sources/newlib-cygwin/winsup/cygwin/libc/rexec.cc

## Purpose

`rexec.cc` implements the legacy BSD `rexec` client path for Cygwin and includes `.netrc` credential parsing support.

## Important APIs/Data Structures

Important APIs are `cygwin_rexec`, the internal `ruserpass`, and the lexical helper `token`. Data structures include `struct macel`, the `macros` array, `macbuf`, token constants such as `LOGIN`, `PASSWD`, `ACCOUNT`, `MACDEF`, and global parser state `cfile` and `tokval`.

## Control Flow

`ruserpass` opens `$HOME/.netrc`, tokenizes machine/default entries, matches the target host or local-domain short name, fills missing username, password, and account pointers, rejects password/account entries from group/world-readable files, and stores macro definitions. `cygwin_rexec` resolves the host, obtains credentials from `.netrc` and `getlogin`, connects with retry on refusal, optionally opens a callback listener for stderr, sends port, username, password, and command strings, then reads a one-byte success indicator.

## Dependencies

Dependencies include Cygwin exception handling, socket wrappers, host lookup, `gethostname`, `getsockname`, `listen`, `accept`, standard file I/O, `.netrc` permissions via `fstat`, and `almost_null` from Cygwin internals.

## Integration Points

This file provides libc compatibility for applications using remote exec. It integrates Cygwin networking with old BSD protocol expectations and local credential discovery.

## Risks

Risks include plaintext password transmission, global `.netrc` parser state, fixed-size token and macro buffers, permissive host matching edge cases, and cleanup of the optional secondary socket. The exception wrapper only catches pointer faults around the top-level operation.

## Test/Build Signals

Build signals are successful C++ compilation with Cygwin networking and signal internals. Tests should cover `.netrc` tokenization, permission rejection, default and machine matching, missing password fallback, connection retry, stderr callback setup, server error text, and invalid pointer handling if supported.
