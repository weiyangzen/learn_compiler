# Research: sources/uclibc-ng/libubacktrace/backtracesymsfd.c

## Purpose
Implements `backtrace_symbols_fd()`, streaming formatted backtrace address information directly to a file descriptor without allocating a result array.

## Important APIs/Data Structures
- Public API: `void backtrace_symbols_fd(void *const *array, int size, int fd)`.
- Uses `struct iovec iov[9]` and `writev()` for each line.
- `WORD_WIDTH`/`BUF_SIZE` size temporary hexadecimal buffers by ELF class.

## Control Flow
For each address, it tries `dladdr()`. If symbol information exists, it builds iovecs for filename, optional `(symbol +/- offset)`, and always appends `[0xaddr]\n`; then writes the assembled vector to `fd`.

## Dependencies
Depends on `<execinfo.h>`, `<dlfcn.h>`, `<link.h>`, `<sys/uio.h>`, stdio/string, and `writev()`.

## Integration Points
Provides the allocation-free companion to `backtrace_symbols()` for crash/debug output paths.

## Risks
Return values from `writev()` are ignored, so partial writes or errors are not reported. Pointer subtraction on `void *` is a compiler extension. Temporary buffers must be large enough for pointer-sized hex strings.

## Test/Build Signals
Runtime checks should write to a pipe or temporary file descriptor and validate one line per input frame, including unknown-symbol fallback and symbol-offset formatting on 32/64-bit builds.
