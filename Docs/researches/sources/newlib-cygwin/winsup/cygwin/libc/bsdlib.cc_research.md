# Research: sources/newlib-cygwin/winsup/cygwin/libc/bsdlib.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/libc/bsdlib.cc` implements BSD compatibility libc helpers for Cygwin, including ttyname discovery, getusershell, login accounting, pseudo-terminal helpers, and miscellaneous aliases.

## Important APIs/Data Structures

functions in this file include `getusershell`, `setusershell`, `endusershell`, `login`, `login_tty`, `logout`, `logwtmp`, `openpty`, `forkpty`, `getloadavg`, `revoke`, `setpassent`, `ttyslot`, `funopen`, and helper logic around `utmp`, `termios`, `winsize`, `ioctl`, `open`, `fork`, and `cygwin` pty behavior.

## Control Flow

The file consists of small BSD API adapters. TTY helpers open and configure ptys, login helpers update utmp/wtmp records, shell helpers iterate configured shell paths, and unsupported legacy interfaces generally return errors while preserving expected symbols.

## Dependencies

Direct include dependencies are `winsup.h`, `stdio.h`, `stdlib.h`, `utmp.h`, `unistd.h`, `sys/ioctl.h`, `fcntl.h`, `err.h`, `path.h`, `fhandler.h`, and 3 more. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `bsdlib.cc`; runtime signals are focused tests of the exported functions and edge-case error paths.
