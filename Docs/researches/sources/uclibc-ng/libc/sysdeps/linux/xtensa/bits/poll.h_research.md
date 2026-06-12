# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/poll.h

## Purpose

Defines Xtensa/Linux poll event bit constants.

## Important APIs/Data Structures

Provides `POLLIN`, `POLLPRI`, `POLLOUT`, normal/band aliases, GNU extensions such as `POLLRDHUP`, and error/hangup/invalid bits.

## Control Flow

No runtime flow exists; the constants are passed to and read from `pollfd.events`/`revents`.

## Dependencies

Depends on Linux poll ABI values and feature-test macros.

## Integration Points

Integrated with `<poll.h>`, `poll`, `ppoll`, and event-loop code.

## Risks

Incorrect event bits make readiness reporting nonsensical while still compiling cleanly.

## Test/Build Signals

Signals are header compile tests and runtime poll tests on pipes/ptys/sockets.
