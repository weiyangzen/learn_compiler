# Research: sources/newlib-cygwin/winsup/cygwin/include/utmpx.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/utmpx.h` declares POSIX utmpx records and maps them onto Cygwin utmp storage.

## Important APIs/Data Structures

`struct utmpx`, `_PATH_UTMPX`, `UTMPX_FILE`, `ut_name`, `ut_xtime`, and `endutxent`, `getutxent`, `getutxid`, `getutxline`, `pututxline`, `setutxent`, `utmpxname`, and `updwtmpx`.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `cygwin/utmp.h`, `sys/time.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `utmpx.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `utmpx.h`.
