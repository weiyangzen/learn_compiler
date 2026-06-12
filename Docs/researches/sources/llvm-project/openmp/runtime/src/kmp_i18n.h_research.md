# Research: sources/llvm-project/openmp/runtime/src/kmp_i18n.h

## Purpose
Declares the OpenMP runtime internationalization and diagnostic interface. It exposes low-level catalog lookup, structured message construction, severity-based printing, fatal error reporting, and convenience macros used throughout the runtime.

## Important APIs/Data Structures
- `kmp_i18n_id_t` is included from generated `kmp_i18n_id.inc` and identifies properties, strings, formats, messages, and hints.
- `__kmp_i18n_catopen`, `__kmp_i18n_catclose`, and `__kmp_i18n_catgets` form the low-level catalog API.
- `KMP_I18N_STR`, `KMP_MSG`, `KMP_HNT`, `KMP_SYSERRCODE`, `KMP_SYSERRMESG`, and `KMP_ERR` are macro front ends for catalog and system messages.
- `kmp_msg_type_t`, `kmp_msg_t`, and `kmp_msg_severity_t` encode message kind, formatted text, numeric code, and severity.
- `__kmp_msg_null` terminates variadic message lists; `__kmp_msg` and `__kmp_fatal` consume those lists.

## Control Flow
The header does not execute code, but it defines the call pattern used by the implementation. Simple callers use `KMP_INFORM`, `KMP_WARNING`, or `KMP_FATAL`, which create a primary catalog message and terminate with `__kmp_msg_null`. More complex callers create a warning or fatal primary message plus system errors and hints, then pass all `kmp_msg_t` objects to `__kmp_msg` or `__kmp_fatal`.

## Dependencies
- Includes `kmp_str.h` for string-buffer related declarations used by the debug dump API.
- Requires generated `kmp_i18n_id.inc`; stale or missing generated IDs break all message macros.
- Uses `errno` indirectly in `KMP_CHECK_SYSFAIL_ERRNO`, so including translation units must have compatible error handling.

## Integration Points
- This is the public internal diagnostic contract for runtime modules such as lock checking, ITT error handling, environment parsing, and system-call wrappers.
- Severity and type enums must match formatting logic in `kmp_i18n.cpp` and message sections in generated catalogs.
- The optional `__kmp_i18n_dump_catalog` debug API integrates with runtime debugging and catalog verification.

## Risks
- The variadic API relies on callers ending lists with `__kmp_msg_null`; missing terminators can walk arbitrary stack data.
- `KMP_MSG` and `KMP_HNT` paste identifiers into generated enum names, so catalog renames create compile-time failures across the runtime.
- The header comments state ownership expectations: helper functions allocate strings, and `__kmp_msg` destroys them. Bypassing that convention can leak or double-free.

## Test/Build Signals
- Build failures in users of `KMP_MSG` or `KMP_HNT` indicate generated catalog ID mismatches.
- Runtime diagnostic tests should verify simple warnings, fatal paths, system-error formatting, suppressed-warning cleanup, and debug catalog dump behavior.
