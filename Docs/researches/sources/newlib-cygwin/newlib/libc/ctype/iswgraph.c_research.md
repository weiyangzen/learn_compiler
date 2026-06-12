# Research: sources/newlib-cygwin/newlib/libc/ctype/iswgraph.c

## Purpose
This file implements the non-locale wrapper for iswgraph.

## Important APIs/Data Structures
The exported API is iswgraph(wint_t c). It delegates to iswgraph_l(c, 0), treating a null locale pointer as the default path used by these wide classifiers.

## Control Flow
Control flow is a single return statement that calls iswgraph_l; all category and multibyte decisions live in the locale-aware implementation.

## Dependencies
It depends on _ansi.h, wctype.h, and the matching _l wide predicate being linked into libc.

## Integration Points
It is compiled through ctype/Makefile.inc in the extended EL/IX set and provides the public C99 non-locale wide predicate.

## Risks
Any semantic bug in the _l implementation is inherited directly. Passing 0 as locale must remain compatible with the helper's default-locale behavior.

## Test/Build Signals
Build signals are successful linkage with the matching _l object and parity tests between the non-locale wrapper and the default-locale _l call.
