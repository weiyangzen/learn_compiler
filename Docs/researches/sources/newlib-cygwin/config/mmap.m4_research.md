# Research: sources/newlib-cygwin/config/mmap.m4

## Purpose

`mmap.m4` blacklists platforms where `mmap` exists but does not satisfy GCC's required file, `/dev/zero`, or anonymous mapping behavior. It converts host knowledge and a small declaration probe into config defines.

## Important APIs and Data Structures

- `GCC_AC_FUNC_MMAP_BLACKLIST` is the only macro.
- Cache variables include `gcc_cv_func_mmap_file`, `gcc_cv_func_mmap_dev_zero`, `gcc_cv_decl_map_anon`, and `gcc_cv_func_mmap_anon`.
- Defines include `HAVE_MMAP_FILE`, `HAVE_MMAP_DEV_ZERO`, and `HAVE_MMAP_ANON`.

## Control Flow

The macro first checks for `<sys/mman.h>` and `mmap`. If either is missing, all mmap capabilities are disabled. Otherwise it sets file and `/dev/zero` mmap support from host OS blacklists, compiles a test for `MAP_ANON` or `MAP_ANONYMOUS`, and sets anonymous mapping support from another host blacklist. Successful categories emit independent defines.

## Dependencies

It depends on `AC_CHECK_HEADER`, `AC_CHECK_FUNC`, `AC_COMPILE_IFELSE`, `<sys/types.h>`, `<sys/mman.h>`, `<unistd.h>`, `host_os`, and known platform behavior.

## Integration Points

GCC and related runtime code use the emitted defines to choose memory allocation and file mapping strategies. The macro is also affected by `no-executables.m4` if link tests are suppressed.

## Risks

Most decisions are static blacklists rather than runtime behavioral tests. New OS variants can be misclassified until added. The file distinguishes file, `/dev/zero`, and anonymous support, so consumers must use the correct define for the mapping mode they need.

## Test and Build Signals

Configure logs should show the mmap header/function checks and each capability decision. Runtime tests that map files, `/dev/zero`, and anonymous pages should pass only when the corresponding define is present.
