# Research: sources/newlib-cygwin/winsup/cygwin/libc/fnmatch.c

## Purpose

`sources/newlib-cygwin/winsup/cygwin/libc/fnmatch.c` implements FreeBSD-derived POSIX filename pattern matching with multibyte and character-class support.

## Important APIs/Data Structures

`fnmatch`, internal `rangematch`, `check_classes_expr`, flags from `fnmatch.h` such as `FNM_PATHNAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, multibyte helpers `mbrtowc`, `wcrtomb`, `towlower`, `wctype`, and collate hooks.

## Control Flow

`fnmatch` converts pattern and candidate bytes to wide characters while walking the pattern. It handles `?`, `*`, bracket expressions, escaping, path separators, leading periods, leading-directory matches, and optional case folding; bracket handling delegates range/class parsing to `rangematch` and `check_classes_expr`.

## Dependencies

Direct include dependencies are `winsup.h`, `sys/cdefs.h`, `fnmatch.h`, `limits.h`, `string.h`, `wchar.h`, `wctype.h`, `collate.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Pattern matching is compatibility-sensitive: multibyte conversion errors, path-separator rules, `FNM_PERIOD`, bracket ranges/classes, escaping, and recursion around `*` can all create subtle shell/glob behavior regressions.

## Test/Build Signals

Build signals are successful libc compilation with wide-character and collate headers. Runtime signals include POSIX fnmatch conformance cases for `*`, `?`, brackets, character classes, path separators, leading periods, escaping, case folding, multibyte input, malformed patterns, and `FNM_LEADING_DIR`.
