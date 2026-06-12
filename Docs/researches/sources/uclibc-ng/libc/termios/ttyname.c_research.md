# Research: sources/uclibc-ng/libc/termios/ttyname.c

## Purpose

Implements `ttyname_r` and `ttyname`, resolving a terminal file descriptor to a device pathname.

## Important APIs/Data Structures

Uses `fstat`, `stat`/`lstat`, directory iteration over device directories, `struct dirent`, device/inode comparisons, and a static buffer for `ttyname`.

## Control Flow

`ttyname_r` validates the fd with `fstat`, checks that it is a character device, searches likely tty device paths/directories for a matching `st_rdev`/inode, copies the path into the user buffer, and reports errors. `ttyname` wraps it with static storage.

## Dependencies

Depends on `<string.h>`, `<errno.h>`, `<assert.h>`, `<unistd.h>`, `<dirent.h>`, and `<sys/stat.h>`.

## Integration Points

Integrated with login/session utilities, stdio diagnostics, and programs that need human-readable tty names.

## Risks

Filesystem namespace assumptions are the main risk; devpts, chroots, containers, and long paths can affect lookup or buffer sizing.

## Test/Build Signals

Signals are runtime tests on `/dev/tty`, ptys, non-character fds, too-small buffers, and missing device-directory entries.
