# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/aliasesi.c

## Purpose
Implements iconv encoding-name canonicalization and built-in alias resolution. It turns user-facing aliases into canonical encoding names consumed by the conversion registry.

## Important APIs/data structures
The exported function is `_iconv_resolve_encoding_name(struct _reent *, const char *)`. Internal helpers are `canonical_form`, which lowercases and maps `-` to `_`, and `find_alias`, which searches the `_iconv_aliases` text table and returns the first token of the matching row.

## Control flow
The resolver rejects aliases containing spaces, carriage returns, or newlines. It allocates a canonical copy, searches the built-in alias table using token-boundary checks, frees the canonical copy, and returns an allocated canonical name or `NULL`.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `newlib.h`, `sys/types.h`, `string.h`, `stdlib.h`, `errno.h`, `ctype.h`, `sys/iconvnls.h`, and `local.h`. Allocation uses `_strdup_r`, `_strndup_r`, and `_free_r`.

## Integration points
`iconv.c` calls this during `_iconv_open_r` for both `to` and `from` names. The returned strings are freed after conversion handlers are opened. `_iconv_aliases` comes from `aliasesbi.c`.

## Risks
The implementation depends on `strnstr`, which must be provided by the configured C library environment. `find_alias` returns `NULL` for comment rows but the generated built-in table is not comment-heavy. Resolver failures do not always set an explicit errno in this file, so callers may see generic failure.

## Test/build signals
Tests should cover case folding, dash-to-underscore normalization, whitespace rejection, substring false positives, missing aliases, and allocation-failure paths. Build requires the generated `_iconv_aliases` symbol to be linked.
