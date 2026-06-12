# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uClibc_stdio.h
## Purpose
Defines the internal stdio ABI: `FILE` structure layout, buffering policy, locking hooks, fpos types, and cookie I/O callbacks.

## Important APIs/Data Structures
Key structures and APIs are `struct __STDIO_FILE_STRUCT`, `__STDIO_fpos_t`, `__STDIO_fpos64_t`, `_IO_cookie_io_functions_t`, buffer-mode constants, and thread-locking macros.
Notable symbols/macros detected in this file:
- `__STDIO_FILE_STRUCT`
- `of`
- `__offmax_t`
- `cookie_read_function_t`
- `cookie_write_function_t`
- `cookie_seek_function_t`
- `cookie_close_function_t`
- `cookie_io_functions_t`
- `__STDIO_BUFFERS`
- `__STDIO_BUFSIZ`
- `__STDIO_BUILTIN_BUF_SIZE`
- `__STDIO_HAS_OPENLIST`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `stddef.h`
- `wchar.h`
- `bits/uClibc_mutex.h`
- `bits/stdio-lock.h`
- `bits/pthreadtypes.h`
- uClibc hidden symbol/alias machinery

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Stdio tests should cover buffered/unbuffered streams, locking, fpos state, and large-file configurations.
