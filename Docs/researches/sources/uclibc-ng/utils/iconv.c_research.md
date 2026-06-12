# Research: sources/uclibc-ng/utils/iconv.c

## Purpose
Implements the command-line `iconv` utility using uClibc's internal iconv implementation and codeset tables.

## Important APIs/Data Structures
- `main()` supports `-f fromcode`, `-t tocode`, `-o outputfile`, `-c`, `-s`, and `-l`.
- Uses `iconv_open`, `iconv`, `iconv_close`, and casts `iconv_t` to `_UC_iconv_t` to set `skip_invalid_input`.
- Includes `wchar.c` directly to access `_UC_iconv_t` and `__iconv_codesets`.
- `IBUF`/`OBUF` are `BUFSIZ` sized streaming buffers.

## Control Flow
The program parses compact options, lists recognized codesets for `-l`, opens a conversion descriptor, optionally enables invalid-input skipping, opens output, then streams each input file through `iconv()`. It preserves incomplete input bytes between reads with `memmove()` and reports incomplete trailing sequences after all files.

## Dependencies
Depends on `porting.h`, `libgen.h` basename behavior, libc stdio/string/iconv/wchar APIs, and uClibc locale data macros.

## Integration Points
Built when `UCLIBC_HAS_LOCALE=y` and also as a host utility with `L_iconv_main`. It is installed as `iconv` by `utils_install`.

## Risks
The direct `_UC_iconv_t` cast couples the utility to internal libc representation. `iconv_open(opts[0], opts[1])` follows libc's `tocode, fromcode` order, which is easy to misread. After `iconv_close(ic)`, the return expression still reads fields through `ic`, which is a use-after-close risk. Error hiding with `-s` suppresses diagnostics but still exits failure.

## Test/Build Signals
Tests should cover `-l`, UTF-8 to/from another supported codeset, stdin/stdout, multiple input files, `-o`, invalid input with and without `-c`, incomplete trailing sequences, and host utility builds with generated locale headers.
