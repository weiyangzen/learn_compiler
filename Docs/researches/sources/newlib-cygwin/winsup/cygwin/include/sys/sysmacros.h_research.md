# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/sysmacros.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/sysmacros.h` provides GNU-compatible device-number split and compose helpers.

## Important APIs/Data Structures

inline `gnu_dev_major`, `gnu_dev_minor`, `gnu_dev_makedev`, and macro aliases `major`, `minor`, and `makedev`.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `sys/types.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `sysmacros.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `sysmacros.h`.
