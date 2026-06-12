# Research: sources/llvm-project/openmp/runtime/src/kmp_str.cpp

## Purpose

`kmp_str.cpp` implements runtime string utility functions declared in `kmp_str.h`. It provides a growable stack-first string buffer, allocated formatting, filename and source-location parsing, case-aware matching helpers, tokenization, replacement/splitting, and numeric parsers for integer and size-like environment values.

## Important APIs and Data Structures

- `KMP_STR_BUF_INVARIANT` encodes debug assertions for `kmp_str_buf_t` ownership, capacity, and used-byte state.
- `__kmp_str_buf_clear`, `reserve`, `detach`, `free`, `cat`, `catbuf`, `vprint`, `print`, and `print_size` manage append-only formatted buffers.
- `__kmp_str_fname_init`, `free`, and `match` split paths into directory and basename and compare path patterns.
- `__kmp_str_loc_numbers`, `__kmp_str_loc_init`, and `__kmp_str_loc_free` parse compiler source-location strings of the form `;file;func;line;col;;`.
- `__kmp_str_eqf` compares filenames using Windows case-insensitive semantics and non-Windows case-sensitive semantics.
- `__kmp_str_format` allocates a formatted C string.
- `__kmp_str_match`, `contains`, `match_true`, and `match_false` implement case-insensitive option matching.
- `__kmp_str_replace`, `split`, and `token` provide in-place string manipulation.
- `__kmp_basic_str_to_int`, `__kmp_str_to_int`, `__kmp_str_to_size`, and `__kmp_str_to_uint` parse bounded numeric values.

## Control Flow

String buffers start with `bulk[512]` storage via the macro initializer. Reserve doubles capacity until the requested size fits, switching from `bulk` to heap storage on first overflow or reallocating heap storage later. Formatted printing loops around `vsnprintf`, copying `va_list` on non-Windows platforms, and expands the buffer until formatting succeeds.

Filename parsing duplicates the input path, normalizes backslashes on Windows, finds the last slash or drive separator, copies the basename, and truncates the directory string in place. Source-location parsing duplicates the compiler string and repeatedly splits it by semicolons, leaving `file` and `func` pointers inside the duplicated bulk allocation.

Boolean matching is prefix-oriented for most accepted strings: true accepts values such as `true`, `on`, `1`, `.true.`, `.t.`, `yes`, and `enabled`; false accepts the analogous negative values. Size parsing skips whitespace, parses decimal digits with overflow tracking, accepts binary unit suffixes from kilo through yotta plus optional `b`, applies a default factor when no unit is present, and returns localized error strings through `error`.

## Dependencies

The file includes `kmp_str.h`, standard varargs/stdio/stdlib headers, `kmp.h`, and `kmp_i18n.h`. It depends on runtime allocation macros (`KMP_INTERNAL_MALLOC`, `KMP_INTERNAL_REALLOC`, `KMP_INTERNAL_FREE`), fatal diagnostics (`KMP_FATAL`), safe string macros, debug assertions, localized strings such as `KMP_I18N_STR(BadUnit)`, and platform macros such as `KMP_OS_WINDOWS`.

## Integration Points

These helpers are used by runtime configuration parsing, diagnostics, source-location handling, and report generation. `__kmp_str_match_true` is directly consumed by the stats output module for environment flags. Filename/source-location helpers integrate with compiler-provided `ident_t::psource` strings. Numeric parsers are suitable for environment variables such as stack sizes, blocktime-like settings, and integer knobs elsewhere in the runtime.

## Risks

- Many helpers modify input strings in place; callers must pass mutable storage to split/token/replace functions.
- `__kmp_str_buf_detach` allocates when the buffer still uses `bulk` but does not reset buffer metadata, so ownership expectations must be followed carefully.
- Prefix matching can accept abbreviated values; this is intentional for runtime options but can surprise strict parsers.
- `__kmp_str_to_uint` accumulates into `size_t` before returning `kmp_uint64`, so the effective range follows `size_t`, not necessarily 64 bits on every target.
- Source-location parsing assumes semicolon-delimited compiler strings; malformed strings degrade to null fields or zero line/column values.
- Windows and non-Windows filename comparisons differ by design, so tests need platform-specific expectations.

## Test and Build Signals

Useful tests include buffer growth and detach/free cycles, repeated `vprint` growth with long strings, filename parsing on POSIX and Windows-style paths, source-location parsing for valid and malformed strings, true/false matching variants, substring matching, tokenization reentrancy, integer overflow saturation, size parser units and bad-unit errors, and whitespace handling. This research pass inspected the listed source file only; no build or test command was run.
