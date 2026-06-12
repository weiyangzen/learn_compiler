# Research: sources/newlib-cygwin/newlib/libc/ctype/iswxdigit.c

## Purpose
This file implements the non-locale hexadecimal wide-character predicate.

## Important APIs/Data Structures
The exported API is iswxdigit(wint_t c). It directly tests ASCII wide ranges for 0-9, a-f, and A-F.

## Control Flow
The function returns true if c falls in one of the three literal ASCII ranges and false otherwise; it does not delegate to locale state.

## Dependencies
It depends on _ansi.h and wctype.h only.

## Integration Points
It is compiled through ctype/Makefile.inc in the extended EL/IX set and provides the C99 iswxdigit API.

## Risks
The implementation intentionally limits hexadecimal digits to ASCII even under Unicode-capable builds; tests should confirm that fullwidth or other digit code points are rejected.

## Test/Build Signals
Build signals are compilation and range tests for characters immediately below, inside, and above each accepted interval.
