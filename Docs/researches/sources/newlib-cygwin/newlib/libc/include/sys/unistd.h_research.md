# Research: sources/newlib-cygwin/newlib/libc/include/sys/unistd.h

## Purpose
This header declares Newlib's POSIX/Unix process, file descriptor, path, user/group, and configuration APIs. It also defines access-mode, seek, file-descriptor, `sysconf`, `pathconf`, and `confstr` constants.

## Important APIs/Data Structures
It declares `environ`, `_exit`, `access`, `alarm`, `chdir`, `chmod`, `chown`, `close`, `posix_close`, `dup`, `exec*`, `fork`, `fpathconf`, `fsync`, `getcwd`, `getegid`, `geteuid`, `getgid`, `getgroups`, `getlogin`, `getopt`, `getpagesize`, `getpid`, `getppid`, `getuid`, `isatty`, `link`, `lseek`, `pathconf`, `pipe`, `read`, `rmdir`, `sbrk`, `sleep`, `sysconf`, `unlink`, `write`, `ftruncate`, `truncate`, `readlink`, `symlink`, at-function variants, and internal underscored syscall hooks under `_LIBC`. Constants include `F_OK/R_OK/W_OK/X_OK`, `SEEK_*`, standard fd numbers, `POSIX_CLOSE_RESTART`, `_SC_*`, `_PC_*`, and Cygwin/RTEMS `_CS_*`.

## Control Flow
Preprocessor feature gates expose APIs by POSIX, BSD, XSI, GNU, Cygwin, RTEMS, and `_LIBC` visibility. Runtime behavior is not implemented here, but declarations route public libc calls and internal underscored syscall hooks to target backends.

## Dependencies
It includes `_ansi.h`, requests `size_t` and `ptrdiff_t`, and includes `sys/cdefs.h`, `sys/types.h`, `sys/_types.h`, and `stddef.h`. Fortify builds include `ssp/unistd.h`.

## Integration Points
This is a major public integration point for applications and for Newlib's syscall retarget layer. Filesystem, process, shell, stdio backend, memory allocation, and configuration-query code all depend on these declarations and constants.

## Risks
Prototype visibility must match standards modes or applications can see missing/conflicting declarations. `_READ_WRITE_RETURN_TYPE` and size parameter choices must match implementation ABI. Constant numeric values for `_SC_*`, `_PC_*`, and `_CS_*` are observable by applications.

## Test/Build Signals
Compile tests should cover all feature macro modes and include orders with `<unistd.h>` and `<sys/unistd.h>`. Runtime tests should exercise descriptor I/O, process IDs, path operations, `sysconf/pathconf/confstr`, seek constants, and retarget underscored hooks on embedded ports.
