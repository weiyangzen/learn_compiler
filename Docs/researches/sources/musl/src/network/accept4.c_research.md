# Research: sources/musl/src/network/accept4.c

## Purpose
- Implements musl's `accept4` support for accept a socket connection with flags.
- Source shape: `.c` file with 23 lines and 657 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `accept4`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Named structures referenced or defined: `struct sockaddr`.
- Direct includes: `sys/socket.h`, `errno.h`, `fcntl.h`, `syscall.h`.

## Control flow
- The main path validates or reshapes public arguments, then delegates to a musl syscall wrapper and returns the kernel result through libc conventions.
- Detected flow features: conditional branches, errno updates, syscall wrapper use.
- Notable calls or callees in the body: `accept`, `socketcall_cp`, `__syscall`.

## Dependencies
- `sys/socket.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `fcntl.h` provides the public POSIX/C interfaces and constants referenced here.
- `syscall.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `accept`, `socketcall_cp`, `__syscall`.

## Integration points
- Integrated with socket, resolver, and network database APIs; the file participates in libc's POSIX networking ABI.
- Symbol-level integration centers on `accept4`.

## Risks
- Boundary checking is critical because packet/name compression and sockaddr handling operate on caller-provided lengths and buffers.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: cover valid and invalid sockaddr/DNS buffers, boundary lengths, compression pointers, and errno-returning syscall failures where applicable.
