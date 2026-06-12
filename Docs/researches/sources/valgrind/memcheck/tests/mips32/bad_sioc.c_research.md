# Research: sources/valgrind/memcheck/tests/mips32/bad_sioc.c

## Purpose
Tests MIPS32 Memcheck ioctl argument checking for socket ioctls with uninitialized argument storage.

## Important APIs/data structures
Uses `socket(PF_INET, SOCK_DGRAM, 0)`, `ioctl` with `SIOCSPGRP` and `SIOCATMARK`, uninitialized locals `pid` and `atmark`, and `close`.

## Control flow
Creates a datagram socket, calls two ioctls with pointers to uninitialized local variables, closes the socket, and exits.

## Dependencies
Depends on Linux socket and ioctl headers available for the MIPS32 build.

## Integration points
Targets architecture-specific syscall/ioctl wrapper behavior in Memcheck.

## Risks
The socket creation result is not checked; if it fails, later ioctl behavior may differ. The uninitialized locals are intentional.

## Test/build signals
Memcheck expected output should include diagnostics related to ioctl argument initializedness where applicable.
