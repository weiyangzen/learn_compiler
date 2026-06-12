# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/iconvnls.c

## Purpose
Provides helper routines that connect iconv conversion descriptors to newlib's locale and multibyte/wide-character support. It also builds paths for iconv-related NLS data files.

## Important APIs/data structures
Exports `_iconv_nls_construct_filename` unconditionally. Under `_MB_CAPABLE`, exports `_iconv_nls_get_mb_cur_max`, `_iconv_nls_is_stateful`, `_iconv_nls_conv`, `_iconv_nls_get_state`, `_iconv_nls_set_state`, and `_iconv_nls_open`. A private `iconv_open1` opens descriptors without alias resolution.

## Control flow
Filename construction chooses `NLS_ENVVAR_NAME` or `ICONV_DEFAULT_NLSPATH`, appends a subdirectory, file, and extension, and returns an allocated path. NLS conversion validates descriptors, turns null output into `ICONV_DONT_SAVE_BIT`, always uses `ICONV_FAIL_BIT`, and dispatches to the descriptor handler. `_iconv_nls_open` chooses `ucs_4_internal` or `ucs_2_internal` based on `wchar_t` width and opens both encoding-to-wide and wide-to-encoding descriptors.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `newlib.h`, `sys/types.h`, `string.h`, `stdlib.h`, `sys/iconvnls.h`, and, under `_MB_CAPABLE`, `wchar.h`, `iconv.h`, `errno.h`, `local.h`, `conv.h`, `ucsconv.h`, and `iconvnls.h`.

## Integration points
Locale setup and wide-oriented streams can call `_iconv_nls_open` to get paired conversion descriptors. `_iconv_nls_conv` exposes stricter conversion semantics than public iconv for locale code.

## Risks
`_iconv_nls_construct_filename` computes `strlen(ext)` before checking whether `ext` is `NULL`, despite the comment saying null extensions are allowed. The no-save path still requires a nonzero `outbytesleft`. The wide-character encoding selection assumes only two- and four-byte useful `wchar_t`.

## Test/build signals
Tests should cover environment-controlled path construction, null extension handling, `_MB_CAPABLE` and non-`_MB_CAPABLE` builds, NLS conversion with null output, unmappable-character hard failure, and `wchar_t` width selection.
