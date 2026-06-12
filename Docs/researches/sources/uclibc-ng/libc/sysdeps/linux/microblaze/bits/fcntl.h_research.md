# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/bits/fcntl.h

## Purpose

This header provides microblaze Linux `fcntl`/`open` flag values, lock structures, and Linux-specific splice/readahead declarations for uClibc.

## Important APIs and Data Structures

Macros: `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`, `O_CLOEXEC`, `O_DIRECT; additional symbols are present in the file.; typedefs: none declared; structs: flock`, `flock64.; function declarations: readahead`.

## Control Flow

There is no executable flow. Feature macros such as `__USE_GNU`, `__USE_XOPEN2K8`, `__USE_LARGEFILE64`, `and __USE_FILE_OFFSET64 select constants`, `aliases`, `and struct flock` layouts.

## Dependencies

It depends on `<sys/types.h>`, optional `<bits/uio.h>`, and the shared `<bits/fcntl-linux.h>` tail include for common Linux declarations.

## Integration Points

It integrates public `<fcntl.h>` with the architecture's Linux flag numbers and large-file ABI.

## Risks

Numeric flag drift breaks kernel calls, while struct layout drift breaks record locking. Large-file macro remapping must match the public ABI selected by feature macros.

## Test/Build Signals

Build signals are compile tests for `open`, `fcntl`, `struct flock`, `struct flock64`, and GNU extensions. Runtime signals are open flag behavior and record-locking calls.
