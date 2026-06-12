# Research: sources/uclibc-ng/libc/termios/speed.c

## Purpose

Implements standard termios speed getters and setters for Linux-style `struct termios`.

## Important APIs/Data Structures

Defines `cfgetospeed`, `cfgetispeed`, `cfsetospeed`, and `cfsetispeed`. Uses `CBAUD`, `CBAUDEX`, `__MAX_BAUD`, and the `IBAUD0` marker for input speed zero semantics.

## Control Flow

Getters mask speed bits from `c_cflag` or return zero when `IBAUD0` is set. Setters validate the speed, update speed bits, and set/clear `IBAUD0` for input speed zero.

## Dependencies

Depends on `<stddef.h>`, `<errno.h>`, `<termios.h>`, and Linux termios speed encoding.

## Integration Points

Integrated with `cfsetspeed.c`, `tcsetattr.c`, and application terminal speed configuration.

## Risks

The `IBAUD0` hack must match `tcsetattr.c`; drift changes how input speed zero is represented.

## Test/Build Signals

Signals are unit tests for each getter/setter and pty tests verifying speeds survive `tcsetattr`/`tcgetattr`.
