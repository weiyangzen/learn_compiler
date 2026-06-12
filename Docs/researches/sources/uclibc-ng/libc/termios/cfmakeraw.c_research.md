# Research: sources/uclibc-ng/libc/termios/cfmakeraw.c

## Purpose

Implements `cfmakeraw`, converting a `struct termios` to raw-mode settings.

## Important APIs/Data Structures

Uses `struct termios` fields `c_iflag`, `c_oflag`, `c_lflag`, `c_cflag`, and `c_cc`, clearing input/output/local processing flags and setting `CS8`/minimum read behavior.

## Control Flow

The function mutates the supplied termios struct in place and returns no value.

## Dependencies

Depends on `<termios.h>` flag definitions.

## Integration Points

Integrated with applications configuring raw terminal/pty input before calling `tcsetattr`.

## Risks

Raw-mode flag sets are user-visible; changing them can affect line discipline, signal generation, and byte processing.

## Test/Build Signals

Signals are compile tests and runtime pty tests comparing raw-mode echo/canonical behavior.
