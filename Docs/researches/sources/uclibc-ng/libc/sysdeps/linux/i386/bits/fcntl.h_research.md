# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/bits/fcntl.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/bits/fcntl.h` defines Linux open, fcntl, locking, lease, splice, and large-file constants plus the architecture layout of file-lock records. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC. Important structures include flock`, `flock64. Extern declarations include extern ssize_t readahead (int __fd`, `__off64_t __offset`, `size_t __count)`, `extern int sync_file_range (int __fd`, `__off64_t __from`, `__off64_t __to,`, `extern ssize_t vmsplice (int __fdout`, `const struct iovec *__iov,`, `extern ssize_t splice (int __fdin`, `__off64_t *__offin`, `int __fdout,`, `extern ssize_t tee (int __fdin`, `int __fdout`, `size_t __len,`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <sys/types.h>`, `#include <bits/fcntl-linux.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
