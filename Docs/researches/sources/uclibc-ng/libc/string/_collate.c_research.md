# Research: sources/uclibc-ng/libc/string/_collate.c

## Purpose

`sources/uclibc-ng/libc/string/_collate.c` implements locale-aware collation and transformation routines for narrow and wide strings.

## Important APIs and Data Structures

Important APIs include `strcoll`, `strcoll_l`, `strxfrm`, `strxfrm_l`, `wcscoll`, `wcscoll_l`, `wcsxfrm`, `and wcsxfrm_l selected by L_* macros. Key structures and helpers include col_state_t`, `lookup`, `init_col_state`, `next_weight`, `store`, collation tables in the current locale, rule masks, and pending backward buffers.

## Control Flow

The selected routine initializes collation state for each input, repeatedly looks up collation items and weights, handles multicharacter sequences and backward/position rules, compares weights for collating order, or stores transformed weights into the destination buffer.

## Dependencies

Direct dependencies: `"_string.h"`, `<ctype.h>`, `<locale.h>`, `<stdlib.h>`, `<errno.h>`, `<assert.h>`

## Integration Points

It integrates with locale-enabled string comparison/transformation and uses `_string.h` to switch between narrow and wide character builds.

## Risks

Risks include invalid multibyte handling, locale table indexing errors, buffer growth for backward collation, inconsistent `_l` and current-locale behavior, and substantial conditional-compilation complexity.

## Test and Build Signals

Signals are locale collation tests for simple ASCII, multibyte input, invalid sequences expecting `EILSEQ`, transformed-length behavior, and wchar/narrow parity.
