# Research: sources/uclibc-ng/libc/stdio/_vfprintf.c

## Purpose
Monolithic implementation source for printf-family parsing, argument preparation, custom printf hooks, and narrow/wide formatted output.

## Important APIs/Data Structures
Depending on `L_*`, `defines parse_printf_format`, `_ppfs_init`, `_ppfs_prepargs`, `_ppfs_setargs`, `_ppfs_parsespec`, `register_printf_function`, `_vfprintf_internal`, `_vfwprintf_internal`, `vfprintf`, `and vfwprintf; key structures include ppfs_t`, `printf_info`, arg type/value arrays, and custom handler tables.

## Control Flow
The parser validates full format strings, records positional and star arguments, prepares `va_list data`, `then the formatter streams literal spans and each conversion through _do_one_spec. Conversions cover integers`, `pointers`, `%n`, `floats via _fpmaxtostr`, `chars/strings`, `wide/narrow transcoding`, `%m`, custom specs, padding, prefixes, precision, width, and alignment.

## Dependencies
Depends on `_stdio.h`, `_fpmaxtostr.h`, `_uintmaxtostr`, `_load_inttype`, `_store_inttype`, locale, wchar, float support, pthread/stdio_ext, and variadic-copy helpers.

## Integration Points
Core output parser for every printf wrapper and the selector files that split helper objects.

## Risks
Very high risk: variadic type decoding, positional arguments, multibyte validity, custom spec registration, floating output, stream orientation, and count overflow/short writes can affect broad libc behavior.

## Test/Build Signals
Tests should include full printf conformance across flags, width/precision stars, positional args, `%n`, integer limits, strings/chars wide and narrow, floats, custom specs, stream errors, and thread locking.
