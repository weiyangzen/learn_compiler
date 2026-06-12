# Research: sources/newlib-cygwin/newlib/libc/posix/readdir.c

## Purpose
`readdir.c` implements fallback `readdir`, returning the next directory entry from a `DIR` stream.

## Important APIs/data structures
The public API is `struct dirent *readdir(DIR *dirp)`. It uses `DIR` fields `dd_fd`, `dd_buf`, `dd_len`, `dd_loc`, and `dd_size`, and calls external `getdents(int fd, void *dp, int count)` to refill the buffer.

## Control flow
The function optionally acquires the directory lock, refills the buffer with `getdents` when `dd_loc` is zero, returns NULL on end or error, skips to refill when the current offset reaches the buffer size, validates each record's `d_reclen`, advances `dd_loc`, skips entries with `d_ino == 0`, releases the lock, and returns the entry pointer inside `dd_buf`.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<dirent.h>` and depends on fallback `DIR` layout, optional `HAVE_DD_LOCK` lock macros, and a target `getdents` implementation.

## Integration points
This is the entry-reading half of fallback directory support created by `opendir.c` and cleaned by `closedir.c`. `glob.c` and `nftw.c` consume it for traversal.

## Risks
Returned pointers become invalid after the next `readdir` on the same stream or after `closedir`. Invalid `d_reclen` handling returns NULL without setting a specific errno. Buffer and record layout must match the target `getdents` ABI.

## Test/build signals
Tests should read known directory contents, skip removed/zero-inode entries if representable, handle end-of-directory, malformed getdents stubs, and lock/unlock behavior under `HAVE_DD_LOCK`.
