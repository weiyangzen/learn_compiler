# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/poll.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/poll.h` defines POSIX poll event masks, `struct pollfd`, and polling entry points.

## Important APIs/Data Structures

`POLLIN`, `POLLPRI`, `POLLOUT`, `POLLERR`, `POLLHUP`, `POLLNVAL`, band aliases, `NPOLLFILE`, `nfds_t`, `struct pollfd`, and prototypes for `poll` and `ppoll`, with SSP redirects included when enabled.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `sys/cdefs.h`, `sys/types.h`, `signal.h`, `ssp/poll.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `poll.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `poll.h`.
