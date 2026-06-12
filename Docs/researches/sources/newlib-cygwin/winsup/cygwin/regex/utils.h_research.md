# Research: sources/newlib-cygwin/winsup/cygwin/regex/utils.h

## Purpose

`regex/utils.h` provides shared utility definitions for the bundled BSD regex implementation. It centralizes duplication limits, character-set sizing, unsigned character typing, assertion policy, and a compatibility `memmove` fallback.

## Important APIs/Data Structures

Important macros are `DUPMAX`, `INFINITY`, `NC_MAX`, and `NC`. `DUPMAX` uses `_POSIX2_RE_DUP_MAX`, `INFINITY` is one greater than that repeat bound, `NC_MAX` is the full signed-char range width, and `NC` selects either the full byte range or 128 entries depending on `MB_CUR_MAX`.

The file also defines `typedef unsigned char uch;` and conditionally defines `NDEBUG` when `REDEBUG` is not enabled.

## Control Flow

This header contains no runtime control flow beyond preprocessor decisions. It configures assertions before including `<assert.h>` and optionally maps `memmove` to `bcopy` for old systems defining `USEBCOPY`.

## Dependencies

The file depends on POSIX `_POSIX2_RE_DUP_MAX`, character limits, `MB_CUR_MAX`, and standard assertion support. Consumers such as `regex2.h`, `regcomp.c`, and `regexec.c` depend on these macros being defined before they compile regex internals.

## Integration Points

`utils.h` is the common setup layer for the regex compiler and executor. `NC` and `uch` feed directly into `cset` sizing and word-boundary classification, while `DUPMAX` constrains counted repetition parsing.

## Risks

`NC` depends on the current multibyte setting, so bitmap assumptions must align with runtime locale behavior. Disabling assertions outside `REDEBUG` means production builds rely on explicit error checks rather than debug assertions. Redefining `INFINITY` could conflict if included with unrelated math headers, though this regex subtree expects the local meaning.

## Test/Build Signals

Build signals include successful compilation of all regex files with and without `REDEBUG` and without macro conflicts. Runtime tests should indirectly cover repeat bounds, single-byte and multibyte bracket sets, word-boundary behavior, and code paths that would assert in debug builds.
