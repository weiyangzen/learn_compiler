# Research: sources/newlib-cygwin/newlib/libc/include/sys/stat.h

## Purpose
This header defines file status structures, file type/mode constants, permission macros, and filesystem metadata function prototypes. It is the Newlib system header behind `stat`, `fstat`, `mkdir`, `chmod`, `umask`, and related POSIX interfaces.

## Important APIs/Data Structures
The central data structure is `struct stat`, with device, inode, mode, link count, owner/group, size, timestamps, block size, and block count fields unless Cygwin overrides it. It defines `_IF*`/`S_IF*` file type bits, permission bits, `S_IS*` predicates, BSD permission aggregate macros, `UTIME_NOW`/`UTIME_OMIT` on selected targets, and prototypes for `chmod`, `fchmod`, `fstat`, `mkdir`, `mkfifo`, `stat`, `umask`, optional `lstat`/`mknod`, `*at` variants, and `futimens`.

## Control Flow
Preprocessor control selects Cygwin's `cygwin/stat.h`, SVR4/MIPS legacy timestamp layouts, or the timespec-based generic layout. Feature gates expose BSD permissions, at-functions, POSIX.1-2008 timestamp functions, and internal `_stat`/`_fstat` prototypes under `_LIBC`.

## Dependencies
It includes `_ansi.h`, `time.h`, `sys/cdefs.h`, `sys/types.h`, and `sys/_timespec.h`. Cygwin builds depend on `cygwin/stat.h`.

## Integration Points
Filesystem syscalls, libc wrappers, build systems, tar/archive code, shell utilities, and POSIX tests consume these definitions. `utimensat` and `futimens` integrate with `struct timespec` from the time headers.

## Risks
`struct stat` layout is ABI-critical and varies by target. Timestamp compatibility macros (`st_atime`, etc.) can collide with field names. Large-file aliases and `stat64` behavior must match implementation choices.

## Test/Build Signals
ABI tests should check `struct stat` size and offsets per target. Functional tests should cover `stat/fstat/lstat`, file type predicates, permission masks, `mkdir/mkfifo`, `umask`, and at/timens functions under the proper feature macros.
