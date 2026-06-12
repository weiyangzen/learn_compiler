# Research: sources/newlib-cygwin/newlib/libc/include/sys/iconvnls.h

## Purpose
This internal header declares Newlib iconv helpers for National Language Support modules. It abstracts stateful converter state, multibyte conversion, module filename construction, and encoding-name resolution.

## Important APIs/Data Structures
Key constants are `NLS_ENVVAR_NAME`, `ICONV_DEFAULT_NLSPATH`, `ICONV_NLS_FROM`, and `ICONV_NLS_TO`. Declared APIs include `_iconv_nls_get_state`, `_iconv_nls_set_state`, `_iconv_nls_is_stateful`, `_iconv_nls_get_mb_cur_max`, `_iconv_nls_conv`, `_iconv_nls_construct_filename`, `_iconv_nls_open`, and `_iconv_resolve_encoding_name`.

## Control Flow
The header itself only declares functions. Runtime flow implied by the API is: resolve encoding names, construct/open NLS module files, inspect or update per-direction conversion state, then convert buffers using a `_reent` error/reporting context.

## Dependencies
It includes `_ansi.h`, `reent.h`, `wchar.h`, and `iconv.h`. It depends on `iconv_t`, `mbstate_t`, `wchar_t`, `size_t`, and `struct _reent`.

## Integration Points
Iconv implementation files and locale/charset conversion code use this interface to load and operate external or table-backed encodings. The `_reent` parameter ties failures and allocation to Newlib's reentrancy model.

## Risks
The interface passes multiple pointer-to-pointer buffer parameters, so implementations must preserve iconv-style pointer/count semantics exactly. Filename construction depends on `NLSPATH` and default paths, which can be target/security sensitive.

## Test/Build Signals
Build signals include iconv modules compiling with this header under narrow and wide-character configurations. Functional tests should cover stateful encodings, invalid sequences, buffer exhaustion, environment path overrides, and round-trip conversion.
