# Research: sources/uclibc-ng/libc/termios/tcsetattr.c

## Purpose

Implements `tcsetattr`, translating libc `struct termios` into kernel layout and applying attributes with the requested timing.

## Important APIs/Data Structures

Uses `struct __kernel_termios`, `TCSETS`, `TCSETSW`, `TCSETSF`, `IBAUD0`, `PARENB`, `CREAD`, `CSIZE`, and verification via `TCGETS` after immediate sets.

## Control Flow

The wrapper maps `TCSANOW`/`TCSADRAIN`/`TCSAFLUSH` to ioctl commands, copies libc fields into kernel layout, clears the `IBAUD0` marker, performs the ioctl, and for `TCSETS` re-reads settings to detect Linux pty silently changing key `c_cflag` bits.

## Dependencies

Depends on `<errno.h>`, `<string.h>`, `<termios.h>`, `<sys/ioctl.h>`, `<sys/types.h>`, and `kernel_termios.h`.

## Integration Points

Integrated with all terminal mode changes, `cfmakeraw`, and speed setters.

## Risks

Translation errors can corrupt terminal modes. The verification step must preserve errno correctly when validation cannot be performed.

## Test/Build Signals

Signals are pty tests for valid/invalid optional actions, raw mode application, speed flags, and pty `c_cflag` validation behavior.
