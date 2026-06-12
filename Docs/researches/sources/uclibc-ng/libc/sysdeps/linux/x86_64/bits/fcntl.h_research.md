# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/fcntl.h

## Purpose

`bits/fcntl.h` defines x86_64 open/fcntl constants, lock structures, and splice-related declarations.

## Important APIs and Data Structures

Visible declarations include macros `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`, `O_CLOEXEC`, `O_DIRECT`, `and 66 more`, `types or tagged layouts flock`, `flock64`, `iovec`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are sys/types.h`, `bits/wordsize.h`, `bits/uio.h`, `bits/fcntl-linux.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the file-control flags, `struct flock layouts`, `large-file variants`, `and helper prototypes visible to libc internals or applications; notable gates are _FCNTL_H`, `__USE_GNU`, `__USE_XOPEN2K8`, `defined __USE_POSIX199309 || defined __USE_UNIX98`, `__USE_LARGEFILE64`, `__WORDSIZE == 64`, `__USE_FILE_OFFSET64`, `defined __USE_BSD || defined __USE_UNIX98`, `defined __USE_XOPEN2K8 || defined __USE_GNU`, `__USE_BSD`, and 2 more. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `sys/types.h`, `bits/wordsize.h`, `bits/uio.h`, `bits/fcntl-linux.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Large-file, 32/64-bit offset, and feature-test gates are the main risks. Layout drift in `flock` or flag values becomes application ABI breakage.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
