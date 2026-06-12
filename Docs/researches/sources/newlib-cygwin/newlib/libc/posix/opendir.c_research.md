# Research: sources/newlib-cygwin/newlib/libc/posix/opendir.c

## Purpose
`opendir.c` implements fallback `opendir` and `fdopendir` for targets without their own directory API.

## Important APIs/data structures
Public APIs are `DIR *opendir(const char *name)` and `DIR *fdopendir(int fd)`. Static helper `_opendir_common(int fd)` allocates and initializes a `DIR` object, including `dd_buf`, `dd_len`, `dd_fd`, `dd_loc`, and `dd_seek`, plus optional `dd_lock` initialization.

## Control flow
`opendir` opens a path with `O_RDONLY | O_DIRECTORY | O_CLOEXEC` and passes the descriptor to `_opendir_common`. `fdopendir` sets `FD_CLOEXEC` on an existing descriptor and also delegates. `_opendir_common` allocates the `DIR`, allocates a 512-byte buffer, initializes fields, closes the descriptor on allocation failure, and returns the initialized directory stream.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<dirent.h>`, `<fcntl.h>`, `<stdlib.h>`, `<unistd.h>`, and `<sys/lock.h>`. It depends on `open`, `fcntl`, `close`, malloc/free, and the fallback `DIR` layout.

## Integration points
This source underpins fallback `readdir`, `closedir`, `rewinddir`, `dirfd`, `glob`, and `nftw`. Lock setup must match lock teardown in `closedir.c`.

## Risks
`fdopendir` returns NULL on `fcntl` failure but does not close the provided descriptor, which callers must understand. The 512-byte buffer is fixed and may be small for targets with large directory records. Optional locking depends on `HAVE_DD_LOCK` and correct `DIR` lock storage.

## Test/build signals
Tests should open valid and invalid directories, use `fdopendir`, verify close-on-exec flag handling, read entries through `readdir`, and close streams without leaks. Build signals include correct exclusion when the target has native `opendir`.
