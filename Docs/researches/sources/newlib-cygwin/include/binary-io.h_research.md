# Research: sources/newlib-cygwin/include/binary-io.h

## Purpose
`binary-io.h` normalizes binary-mode file I/O across hosts where text and binary streams differ. It is meant to be included after `<fcntl.h>` and `<stdio.h>` so platform macros and declarations are already available.

## Important APIs/Data Structures
The main exported macro is `SET_BINARY(fd)`. The header also normalizes `O_BINARY` and `O_TEXT` for `_O_BINARY` platforms, maps `setmode` and `fileno` to MSVC-style names when needed, and defines `O_BINARY` as zero on systems where binary mode is the default.

## Control Flow
At preprocessing time, the header checks whether `O_BINARY` exists or can be mapped from `_O_BINARY`. If binary mode is meaningful, it includes or maps the platform `setmode` interface and defines `SET_BINARY(fd)` to switch a file descriptor. On DJGPP it avoids setting console descriptors to binary by checking `isatty`.

## Dependencies
The header depends on macros and declarations normally provided by `<fcntl.h>`, `<stdio.h>`, `<io.h>`, and, for DJGPP, `<unistd.h>`. Platform branches recognize MS-compatible compilers, BeOS, EMX, DJGPP, and Cygwin.

## Integration Points
Command-line tools that process object files or archives use `SET_BINARY` on input or output descriptors to prevent newline translation and control-character handling from corrupting binary formats. It is especially relevant to binutils-style programs running on DOS/Windows-like hosts.

## Risks
Including the header too early may miss `O_BINARY` or conflict with `fileno` declarations. DJGPP intentionally skips console descriptors, so behavior differs between terminal and redirected I/O. On hosts where `O_BINARY` is zero, `SET_BINARY` compiles to nothing and callers must not depend on side effects.

## Test/Build Signals
Build signals include successful compilation on POSIX, Cygwin, MinGW/MSVC-like, DJGPP, and BeOS-like configurations. Runtime smoke tests should compare byte-for-byte output for binary files containing newlines and control characters when stdout or files are redirected.
