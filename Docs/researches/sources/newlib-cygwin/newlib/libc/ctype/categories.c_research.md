# Research: sources/newlib-cygwin/newlib/libc/ctype/categories.c

## Purpose
This file provides Unicode category lookup for wide-character classifiers.

## Important APIs/Data Structures
It defines a packed struct _category with cat, first, and delta fields, includes generated categories.t into a static categories array, and exposes enum category category(wint_t ucs).

## Control Flow
category delegates to bisearch_cat, which first rejects code points outside the table range, then binary-searches interval records and returns the matched category or -1.

## Dependencies
It depends on wctype.h, stdint.h, categories.h, and generated categories.t produced by mkcategories/mkunidata.

## Integration Points
The _l wide-character classifiers consume category() to implement Unicode-aware predicates under _MB_CAPABLE.

## Risks
The packed bit-field layout assumes category values and Unicode range widths fit the declared fields. Stale or malformed generated categories.t can shift classification behavior across every wide predicate.

## Test/Build Signals
Build signals are successful inclusion of categories.t and successful compilation of bit-field initializers. Functional signals come from isw*_l tests over Unicode category boundaries.
