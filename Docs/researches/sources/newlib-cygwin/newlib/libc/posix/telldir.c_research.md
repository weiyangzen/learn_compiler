# Research: sources/newlib-cygwin/newlib/libc/posix/telldir.c

## Purpose
Implements fallback `telldir`, private `_seekdir`, and `_cleanupdir` state management for directory stream cookies.

## Important APIs/Data Structures
`struct ddloc`, `dd_hash`, `dd_loccnt`, `telldir`, `_seekdir`, `_cleanupdir`, `NDIRHASH`, and `SINGLEUSE`.

## Control Flow
`telldir` allocates a cookie record with the current `DIR` seek and buffer offsets and stores it in a hash table. `_seekdir` finds the cookie, seeks the directory fd, replays `readdir` until the saved buffer offset, and frees the cookie under `SINGLEUSE`. `_cleanupdir` removes all cookie records for a closed directory.

## Dependencies
`dirent.h`, `unistd.h`, `stdlib.h`, `sys/lock.h`, `lseek`, `readdir`, and fallback `DIR` internals such as `dd_fd`, `dd_seek`, and `dd_loc`.

## Integration Points
Backs `seekdir.c` and fallback `closedir` cleanup paths on `!HAVE_OPENDIR` configurations.

## Risks
Cookie storage is global and protected only when locking support is enabled. Single-use cookies avoid unbounded growth but differ from implementations where cookies are reusable. Replaying `readdir` assumes directory contents and offsets remain coherent.

## Test/Build Signals
Compiled only under `!HAVE_OPENDIR`; `telldir` is EL/IX level 2 or higher. Tests should cover repeated telldir calls, single-use seek behavior, rewind via loc zero, cleanup on close, and multithreaded locking builds.
