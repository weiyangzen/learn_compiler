# Research: sources/musl/include/stdio.h

## Purpose
Declares ISO C/POSIX standard I/O streams, file operations, formatted I/O, memory streams, descriptor streams, and GNU/BSD extensions. The file has 231 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `fpos_t`, `cookie_io_functions_t`. Public records/enums include `_G_fpos64_t`, `_IO_cookie_io_functions_t`. Function declarations include `fopen`, `freopen`, `fclose`, `remove`, `rename`, `feof`, `ferror`, `fflush`, `clearerr`, `fseek`, `ftell`, `rewind`, `fgetpos`, `fsetpos`, `fread`, `fwrite`, `fgetc`, `getc`, plus 71 more. Extern objects include `stdin`, `stdout`, `stderr`. Representative object-like macros/constants include `NULL`, `SEEK_SET`, `SEEK_CUR`, `SEEK_END`, `BUFSIZ`, `FILENAME_MAX`, `FOPEN_MAX`, `TMP_MAX`, `L_tmpnam`, `L_ctermid`, `P_tmpdir`, `L_cuserid`, `tmpfile64`, `fopen64`, `freopen64`, `fseeko64`, `ftello64`, `fgetpos64`, `fsetpos64`, `fpos64_t`, plus 1 more. Function-like macros include `NULL`, `EOF`, `stdin`, `stdout`, `stderr`, `RENAME_NOREPLACE`, `RENAME_EXCHANGE`, `RENAME_WHITEOUT`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `FILE`, `__isoc_va_list`, `size_t`, `struct__IO_FILE`, `ssize_t`, `off_t`, `va_list`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `_LARGEFILE64_SOURCE`, `__cplusplus`.

## Integration Points
Integrates the opaque `FILE` ABI, POSIX file descriptors, memory streams, formatted I/O engines, and extension headers such as `stdio_ext.h`.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stdio.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
