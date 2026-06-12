# Research: sources/newlib-cygwin/winsup/cygwin/ipc.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/ipc.cc` implements `ftok`, the System V IPC key generator.

## Important APIs/Data Structures

`ftok(const char *path, int id)`, `stat`, `struct stat`, `key_t`, and bit packing from inode, device, and project id fields.

## Control Flow

`ftok` stats the path, returns `(key_t)-1` on failure, then combines low inode bits, low device bits, and the low project-id byte into a System V IPC key. There is no shared state or allocation.

## Dependencies

Direct include dependencies are `winsup.h`, `sys/stat.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `ipc.cc`; runtime signals are focused tests of the exported functions and edge-case error paths.
