# Research: sources/uclibc-ng/libc/stdio/_stdio.h

## Purpose
Private stdio contract for uClibc: stream state macros, custom stream hooks, buffering helpers, transition helpers, and internal prototypes.

## Important APIs/Data Structures
Defines macros around `FILE fields`, `hidden prototypes for _stdio_fopen`, `__stdio_READ`, `__stdio_WRITE`, transitions, formatted I/O internals, open-list locks, fake stream file descriptors, and wide/mbstate helpers.

## Control Flow
Header-only control flow is expressed as macros: validate stream state, read/write through custom or fd-backed backends, transition orientation, manipulate buffers, and conditionally lock open-file lists.

## Dependencies
Depends on libc headers including `<features.h>`, `<stdio.h>`, `<unistd.h>`, `<fcntl.h>`, mutex bits, and optional wchar support.

## Integration Points
Included by nearly every stdio source; it is the shared ABI for private `FILE` layout access.

## Risks
Highest risk file in this subset because small macro changes alter buffering, locking, custom stream, and formatted I/O behavior globally.

## Test/Build Signals
Build matrix must cover buffered/unbuffered, threads/no threads, wchar/no wchar, custom streams, and debug validation builds.
