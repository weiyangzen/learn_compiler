# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/fcntl.h

## Purpose

This header provides mips Linux `fcntl`/`open` flag values, lock structures, and Linux-specific splice/readahead declarations for uClibc.

## Important APIs and Data Structures

Macros: `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_APPEND`, `O_SYNC`, `O_NONBLOCK`, `O_NDELAY`, `O_CREAT`, `O_TRUNC`, `O_EXCL`, `O_NOCTTY`, `O_FSYNC`, `O_ASYNC`, `O_NOFOLLOW`, `O_DIRECTORY`, `O_CLOEXEC`, `O_DIRECT; additional symbols are present in the file.; typedefs: flock_t.; structs: flock`, `flock64.; function declarations: readahead`.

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
