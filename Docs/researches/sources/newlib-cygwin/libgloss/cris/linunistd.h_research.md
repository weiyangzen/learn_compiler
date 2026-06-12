# Research: sources/newlib-cygwin/libgloss/cris/linunistd.h

## Purpose
Defines CRIS Linux-compatible syscall numbers and helper macros used by generated syscall veneers and libnosys warnings. The file is 432 lines and belongs to the `cris` libgloss area.

## Important APIs/data structures
- Included interfaces: `"../config.h"`, `"libnosys/warning.h"`, `<unistd.h>`, `<errno.h>`.
- Important macros/constants: `_ASM_ELINUX_UNISTD_H_`, `__NR_setup`, `__NR_exit`, `__NR_fork`, `__NR_read`, `__NR_write`, `__NR_open`, `__NR_close`, `__NR_waitpid`, `__NR_creat`, `__NR_link`, `__NR_unlink`, `__NR_execve`, `__NR_chdir`, `__NR_time`, `__NR_mknod`, `__NR_chmod`, `__NR_chown`, ... .

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"../config.h"`, `"libnosys/warning.h"`, `<unistd.h>`, `<errno.h>`.
- Referenced syscall/host operation constants include `__NR_setup`, `__NR_exit`, `__NR_fork`, `__NR_read`, `__NR_write`, `__NR_open`, `__NR_close`, `__NR_waitpid`, `__NR_creat`, `__NR_link`, `__NR_unlink`, `__NR_execve`, `__NR_chdir`, `__NR_time`, `__NR_mknod`, `__NR_chmod`, `__NR_chown`, `__NR_break`, `__NR_oldstat`, `__NR_lseek`.
- Runtime/link dependencies: global `errno` and newlib error reporting, user program `main`, C runtime `_init`.

## Integration points
- Integrated as a shared header contract for sibling wrappers and generated stubs in the same architecture directory.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `__NR_setup`, `__NR_exit`, `__NR_fork`, `__NR_read`, `__NR_write`, `__NR_open`, `__NR_close`, `__NR_waitpid`, `__NR_creat`, `__NR_link`, `__NR_unlink`, `__NR_execve`.
- Notable implementation tokens are `main`, `_init`, `errno`.
- Source comments identify the component as: Support for syscalls for cris*-axis-linux-gnu and simulators This file contains the system call numbers, and stub macros for libc.
