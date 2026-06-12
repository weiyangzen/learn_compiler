# Research: sources/musl/include/fcntl.h

## Purpose
Declares file-opening, descriptor-control, advisory-locking, allocation, and Linux/GNU descriptor extension APIs plus their flag constants. The file has 218 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `flock`, `file_handle`, `f_owner_ex`. Function declarations include `creat`, `fcntl`, `open`, `openat`, `posix_fadvise`, `posix_fallocate`, `lockf`, `fallocate`, `name_to_handle_at`, `open_by_handle_at`, `readahead`, `sync_file_range`, `vmsplice`, `splice`, `tee`. Representative object-like macros/constants include `O_SEARCH`, `O_EXEC`, `O_TTY_INIT`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `F_OFD_GETLK`, `F_OFD_SETLK`, `F_OFD_SETLKW`, `F_DUPFD_CLOEXEC`, `F_RDLCK`, `F_WRLCK`, `F_UNLCK`, `FD_CLOEXEC`, `AT_SYMLINK_NOFOLLOW`, `AT_REMOVEDIR`, `AT_SYMLINK_FOLLOW`, `AT_EACCESS`, `POSIX_FADV_NORMAL`, `POSIX_FADV_RANDOM`, plus 8 more. Function-like macros include `O_ACCMODE`, `AT_FDCWD`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`, `bits/fcntl.h`. `bits/alltypes.h` type requests: `off_t`, `pid_t`, `mode_t`, `size_t`, `ssize_t`, `struct_iovec`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_LARGEFILE64_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h`, `bits/fcntl.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
Flag values must match kernel and POSIX ABI values, and variadic `open`/`fcntl` prototypes rely on callers passing mode or command-specific arguments correctly.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/fcntl.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
