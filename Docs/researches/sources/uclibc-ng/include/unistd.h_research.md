# Research: sources/uclibc-ng/include/unistd.h

## Purpose
Defines the main POSIX/X/Open process, file descriptor, filesystem, identity, and miscellaneous system interfaces exposed by uClibc-ng through `<unistd.h>`. It is a declaration and feature-selection header, not an implementation file.

## Important APIs/Data Structures
Important exported APIs include `access`, `faccessat`, `lseek/lseek64`, `close`, `read`, `write`, `pread/pwrite`, `pipe/pipe2`, `alarm`, `sleep`, `pause`, `ownership and directory calls`, `exec*`, `_exit`, `pathconf/sysconf`, `PID/session/user/group functions`, `fork/vfork`, `terminal helpers`, `link/unlink APIs`, `login helpers`, `host/domain APIs`, `sync/truncate/brk/sbrk`, `syscall`, `lockf`, `fdatasync`, `crypt`, `swab`, `getentropy`, `and gettid. It defines constants such as POSIX version macros`, `STDIN_FILENO`, `R_OK`, `SEEK_*`, `F_LOCK values`, `and libc-private smallint/smalluint`.

## Control Flow
Preprocessor feature macros drive all visible declarations. The file first selects POSIX/XOPEN version constants, includes option headers, declares common types, then exposes function groups behind `__USE_*`, `__UCLIBC_*`, `_LIBC`, `and large-file conditionals. Large-file APIs redirect names to 64-bit variants through __REDIRECT` or macro aliases.

## Dependencies
Depends on `features.h`, `bits/posix_opt.h`, `bits/uClibc_posix_opt.h`, `bits/environments.h`, `bits/types.h`, `stddef.h`, `bits/confname.h`, `and bits/getopt.h under feature gates. It also relies on libc visibility macros such as libc_hidden_proto`, `__THROW`, `__wur`, and redirect helpers from the uClibc headers.

## Integration Points
This is the public ABI declaration hub for many libc syscall wrappers and high-level POSIX helpers. Internal libc builds use the `_LIBC` sections for no-cancel variants and hidden prototypes, while applications consume only declarations selected by feature-test macros.

## Risks
Feature-gate drift can expose nonportable declarations or hide required POSIX APIs. The large-file redirection blocks must remain consistent with implementation symbol names. The duplicate `libc_hidden_proto(unlink)` is harmless but signals that edits should be checked carefully. Cancellation-point comments are contractual and must match implementation behavior.

## Test/Build Signals
Build coverage comes from compiling libc and application probes with varied feature macros, especially `_GNU_SOURCE`, `_FILE_OFFSET_BITS=64`, `_DEFAULT_SOURCE`, `and _LIBC`. Link tests should verify that declared symbols exist for enabled uClibc configuration options and that hidden no-cancel prototypes resolve only in libc builds.
