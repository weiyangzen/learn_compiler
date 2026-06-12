# Research: sources/newlib-cygwin/newlib/testsuite/newlib.iconv/iconvjp.c

## Purpose
This test validates Japanese `iconv` conversions among enabled encodings such as UTF-8, EUC-JP, SHIFT-JIS, and UCS-2-INTERNAL. It checks that every enabled source encoding converts to every enabled destination encoding and exactly matches reference byte arrays.

## Important APIs/Data Structures
Large static byte arrays hold reference strings in each encoding. `struct iconv_data { int len; char *name; char *data; }` describes each enabled encoding. `descs` stores opened `iconv_t` descriptors and `ob` is the shared output buffer. The test uses `iconv_open`, `iconv`, `iconv_close`, `perror`, and `CHECK`.

## Control Flow
Conditional compilation selects enabled encodings. `main` opens a descriptor for each source/destination pair, resets conversion state with `iconv(..., NULL, NULL, ...)`, performs the conversion, checks output length, compares each output byte to the destination reference, logs success, then closes every descriptor. Alternate `main` definitions skip cleanly if iconv or all relevant converters are disabled.

## Dependencies
The file depends on `<iconv.h>`, `<errno.h>`, `<newlib.h>`, `check.h`, and newlib feature macros such as `_ICONV_ENABLED` and `_ICONV_FROM_ENCODING_UTF_8`. The exact reference arrays are only compiled when corresponding converter macros are present.

## Integration Points
It is part of `newlib.iconv` tests and exercises the configured newlib iconv module. It bridges compile-time converter selection with runtime conversion correctness.

## Risks
The `CONVERSIONS` descriptor array size is a fixed maximum, so it must remain consistent with possible enabled entries. Byte-for-byte comparisons are strict and include array sizes from `sizeof`, so embedded NULs and terminators are part of the contract. The diagnostic for mismatched bytes prints the source byte where it labels an input value, which can confuse debugging but does not affect pass/fail behavior.

## Test/Build Signals
A full pass prints successful conversion lines and exits 0. Missing converter support produces a skip-style message with exit 0. Conversion failures or mismatches trigger `CHECK(ERROR)` and abort.
