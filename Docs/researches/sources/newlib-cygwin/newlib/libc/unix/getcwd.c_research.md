# Research: sources/newlib-cygwin/newlib/libc/unix/getcwd.c

## Purpose
Implements `getcwd` by walking upward from `.` to `/`, discovering each path component from parent directory entries, and building the absolute path backward.

## Important APIs/Data Structures
Exported/local functions or labels: `getcwd`, `notfound`, `err`. Key macros/constants: `bcopy`, `ISDOT`. Data structures touched: `named structs`, `DIR`.

## Control Flow
It allocates output and parent-path buffers as needed, stats root and current directories, repeatedly opens `..`, compares device/inode pairs, scans entries with `readdir`, prepends component names, and stops at root.

## Dependencies
headers `<sys/param.h>`, `<sys/stat.h>`, `<errno.h>`, `<dirent.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<reent.h>`, `<_syslist.h>`; POSIX-like file, directory, terminal, or signal syscall layer.

## Integration Points
Integrated as optional Unix compatibility APIs layered over the target file, directory, terminal, and signal primitives.

## Risks
The algorithm is expensive and depends on stable inode/device metadata while walking. Directory permission errors, mount points, path growth, and caller-provided zero-sized buffers are important edge cases.

## Test/Build Signals
Test signal: POSIX compatibility tests on paths, descriptors, terminal behavior, signals, or utmp/password fixtures depending on the API; also run target build to catch missing syscall hooks. Source footprint: 267 lines in the listed source file.
