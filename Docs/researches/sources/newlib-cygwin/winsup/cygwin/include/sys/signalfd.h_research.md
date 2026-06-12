# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/signalfd.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/signalfd.h` declares the Linux-compatible signalfd API and result record layout.

## Important APIs/Data Structures

`SFD_CLOEXEC`, `SFD_NONBLOCK`, `struct signalfd_siginfo`, and `signalfd(int, const sigset_t *, int)`.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `stdint.h`, `sys/_default_fcntl.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `signalfd.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `signalfd.h`.
