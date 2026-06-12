# Research: sources/newlib-cygwin/newlib/libc/ctype/iswctype_l.c

## Purpose
This file implements descriptor-driven locale-aware wide-character classification.

## Important APIs/Data Structures
The exported API is iswctype_l(wint_t c, wctype_t desc, struct __locale_t *locale). It consumes WC_* descriptor constants from local.h and dispatches to concrete isw*_l predicates.

## Control Flow
A switch maps each supported descriptor to the corresponding locale-aware predicate with the same locale argument. Unknown descriptors return 0.

## Dependencies
It depends on _ansi.h, wctype.h, local.h, and all concrete locale-aware wide predicate APIs.

## Integration Points
It is the locale-aware classification dispatcher used by public iswctype_l callers and descriptor-based wide classification flows.

## Risks
Invalid locale objects have undefined behavior in the delegated predicates. Descriptor values must match local.h and any wctype_l descriptor producer.

## Test/Build Signals
Build signals are tests for every descriptor under default and non-default locales, plus unknown descriptor behavior.
