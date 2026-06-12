# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/clipboard.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/clipboard.h` defines the Cygwin `/dev/clipboard` binary header used to attach format and timestamp metadata to clipboard payloads.

## Important APIs/Data Structures

`CYGWIN_NATIVE`, `CYGWIN_VERSION`, `CYGWIN_OLD`, `CYGWIN_PUBLIC`, `CYGWIN_OEM`, and `struct cygcb_t` with `cb_size`, `cb_time`, `cb_version`, `cb_sec`, and `cb_usec` fields.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

This header has no direct include dependency in the listed file; it depends on surrounding Cygwin/newlib include order only for any externally supplied types.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `clipboard.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `clipboard.h`.
