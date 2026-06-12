# Research: sources/newlib-cygwin/newlib/libc/posix/dirfd.c

## Purpose
`dirfd.c` implements the fallback `dirfd` function for configurations without a target-provided directory implementation.

## Important APIs/data structures
The public API is `int dirfd(DIR *dirp)`. It delegates to the `__dirfd(dirp)` macro or inline accessor provided by `<dirent.h>`.

## Control flow
The function directly returns `__dirfd(dirp)` with no additional branching.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<dirent.h>` and depends on the fallback `DIR` layout exposing a usable `__dirfd` accessor.

## Integration points
This function pairs with fallback `opendir.c`, `fdopendir`, and directory traversal users such as `nftw` or application code that needs the underlying descriptor.

## Risks
No NULL check is performed; passing an invalid `DIR *` has undefined behavior. The function is only correct if `<dirent.h>`'s `__dirfd` matches the `DIR` allocation and initialization used by `opendir.c`.

## Test/build signals
Tests should verify that `dirfd(opendir(path))` returns an open descriptor referring to the directory and that `fdopendir` preserves the expected descriptor. Build signals include successful compilation with the fallback `DIR` definition.
