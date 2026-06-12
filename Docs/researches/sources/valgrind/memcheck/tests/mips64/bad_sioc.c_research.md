# Research: sources/valgrind/memcheck/tests/mips64/bad_sioc.c

## Purpose
Tests MIPS64 Memcheck ioctl checking for selected socket ioctls with uninitialized pointed-to data.

## Important APIs/data structures
Uses `socket`, `ioctl`, `SIOCSPGRP`, `SIOCATMARK`, `pid_t pid`, `int atmark`, and `close`.

## Control flow
Opens an IPv4 datagram socket, invokes the two ioctls with pointers to uninitialized locals, closes the descriptor, and exits.

## Dependencies
Depends on Linux socket/ioctl headers and MIPS64 syscall ABI.

## Integration points
Targets architecture-specific Valgrind ioctl wrappers for socket control operations.

## Risks
The socket fd is not checked before use. The intentional uninitialized data can be optimized differently if build flags change.

## Test/build signals
Memcheck should produce the architecture-specific expected diagnostics for ioctl argument checking.
