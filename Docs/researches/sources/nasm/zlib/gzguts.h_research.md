# Research: sources/nasm/zlib/gzguts.h

## Purpose

`gzguts.h` is the private support header for zlib's `gz*` file APIs. It centralizes platform feature detection, low-level I/O compatibility macros, gzip buffer sizing, stream mode constants, and the internal `gz_state` layout used by gzip read/write implementation files.

## Important APIs/Data Structures

- `gz_state` embeds the public-facing `struct gzFile_s` fields first, then tracks file descriptor, path, buffer ownership, transparent/direct mode, read/write state, pending seeks, errors, and an in-place `z_stream`.
- `gz_statep` is the internal pointer type passed among gzip helpers.
- `GZBUFSIZE`, `GZ_NONE`, `GZ_READ`, `GZ_WRITE`, `GZ_APPEND`, `LOOK`, `COPY`, and `GZIP` encode buffer defaults and state-machine modes.
- `gz_error()`, `gz_strwinerror()`, and `gz_intmax()` are shared internal helpers declared here.
- `GT_OFF(x)` detects unsigned values that exceed the signed `z_off64_t` range in configurations where `z_off64_t` is only as wide as `int`.

## Control Flow

The header itself has no runtime flow, but it shapes `gz*` implementation flow: open/read/write code initializes `gz_state`, allocates `in` and `out` buffers using `want` and `size`, switches `mode` among read/write/append, switches read processing through `LOOK`, `COPY`, and `GZIP`, and records errors through `err` and `msg`.

Platform flow is controlled at compile time. Large-file macros are normalized first, Windows and POSIX I/O names are mapped next, `HAVE_VSNPRINTF` is inferred for several compilers, and `zstrerror()` is mapped either to Windows CE error formatting or to `strerror(errno)`.

## Dependencies

The header depends on `zlib.h`, C runtime headers such as `stdio.h`, `fcntl.h`, and optionally `string.h`, `stdlib.h`, `limits.h`, `io.h`, and Windows headers. It assumes gzip file implementation files will provide `gz_error()` and `gz_intmax()`. In this NASM copy, `zconf.h` defines `Z_SOLO`, so normal gzip file code may be excluded elsewhere even though this private header retains declarations.

## Integration Points

`zutil.c` includes this header when not building `Z_SOLO`, and gzip implementation units normally include it to manipulate the internal state behind `gzFile`. The embedded `z_stream` links `gz*` file operations to deflate/inflate engines, and the first field matching `struct gzFile_s` supports the public `gzgetc()` macro's direct access to buffered bytes.

## Risks

The header is platform-sensitive: incorrect feature macros can map I/O or formatting functions incorrectly. `gz_state` layout must stay compatible with the public `gzgetc()` macro's assumptions. `Z_SOLO` builds can make some declarations unreachable or unused. Offset comparisons through `GT_OFF()` depend on exact integer widths, so large-file support changes deserve careful review.

## Test/Build Signals

Useful signals include compiling both `Z_SOLO` and non-`Z_SOLO` variants, exercising `gzopen`/`gzdopen`/`gzread`/`gzwrite` on supported builds, checking Windows and POSIX I/O macro paths, and testing large offset seek/tell behavior near `z_off64_t` limits.
