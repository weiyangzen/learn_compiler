# Research: sources/valgrind/coregrind/pub_core_libcfile.h

## Purpose
Declares core file and socket helper APIs built around Valgrind's kernel-interface types and libc replacement layer.

## Important APIs/Data Structures
Exports safe fd movement, `fcntl`, fd-to-filename/mode resolution, file sizing, xattr lookup, directory/executable checks, socket/connect/network byte-order helpers, `pread`, `mkstemp`, startup working directory recording, and `realpath`.

## Control Flow
Core code calls these wrappers for filesystem and network operations without relying directly on host libc. Startup records cwd and later modules resolve paths or open sockets/files.

## Dependencies
Includes `pub_tool_libcfile.h`; callers are expected to include `pub_core_vki.h` first for kernel socket types.

## Integration Points
Used by logging sinks, debuginfo loading, executable discovery, proc emulation, xtree output, gdbserver sockets/FIFOs, and startup configuration.

## Risks
`pread` notes platform inconsistency around file position. `safe_fd` is important to avoid colliding with client fds. Socket and path helpers must respect platform kernel ABI.

## Test/Build Signals
Tests should cover fd safety, executable/setuid checks, temp file names, socket logging connection strings, startup cwd, and path canonicalization.
