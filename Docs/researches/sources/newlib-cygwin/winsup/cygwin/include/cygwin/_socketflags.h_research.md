# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/_socketflags.h

## Purpose
Defines Cygwin/GNU extension flags that can be ORed into the `socket(2)` type argument.

## Important APIs/Data Structures
The public flags are `SOCK_NONBLOCK` and `SOCK_CLOEXEC`. When compiling inside Cygwin, `_SOCK_FLAG_MASK` marks the high-byte extension flag range.

## Control Flow
There is no runtime control flow.

## Dependencies
The header is self-contained.

## Integration Points
Socket headers include this so applications can atomically request nonblocking and close-on-exec sockets at creation time. Cygwin internals use `_SOCK_FLAG_MASK` to strip or validate extension bits.

## Risks
Flag values must not collide with socket type values. Only internal builds should rely on `_SOCK_FLAG_MASK`.

## Test/Build Signals
Compile tests should use `socket(AF_*, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, ...)`. Runtime tests should verify resulting fd flags and nonblocking mode.
