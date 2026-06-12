# Research: sources/uclibc-ng/libc/misc/ctype/isdigit.c

## Purpose

`sources/uclibc-ng/libc/misc/ctype/isdigit.c` is a compile-selector translation unit for `isdigit`. It defines `L_isdigit` and includes the shared `ctype.c` implementation so the build gets a dedicated object for classification of decimal digits with a specialized digit fast path.

## Important APIs/Data Structures

- Selector macro: `L_isdigit`.
- Exported API: `isdigit(...)`.
- Shared implementation selector in `ctype.c`: `digit` / `_ISdigit`.
- Hidden aliases and strong aliases are provided by the selected `ctype.c` block when configured.

## Control Flow

The preprocessor selects the `isdigit` block from `ctype.c`. The generated function either queries ctype tables, dispatches to C-locale helper macros when tables are disabled, or performs direct ASCII conversion for `isascii`/`toascii`; conversion functions return the original character when outside the table domain.

## Dependencies

The file depends on `ctype.c` and on configuration symbols controlling table use, signed-char table offsets, xlocale, enforced/checked/unsafe domain behavior, and SUSv4 legacy ASCII functions.

## Integration Points

It integrates `isdigit` with the libc ctype ABI while keeping the common table and domain-checking logic centralized in `ctype.c`. `Makefile.in` decides whether this source is built based on base and xlocale feature options.

## Risks

The risk is that the selector macro, locale mode, and build feature gate must stay aligned. Domain handling is configuration-sensitive: enforced mode aborts on invalid inputs, checked mode returns false or unchanged values, and unsafe mode trusts callers.

## Test/Build Signals

Build signals are a single `isdigit` symbol in this object and no duplicate definitions from other ctype selectors. Behavioral tests should cover EOF, negative values, standard ASCII inputs, and locale-specific `_l` table lookup where applicable.
