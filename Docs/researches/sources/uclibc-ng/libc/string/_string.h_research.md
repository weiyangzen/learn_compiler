# Research: sources/uclibc-ng/libc/string/_string.h

## Purpose

`sources/uclibc-ng/libc/string/_string.h` is a private helper header for shared narrow/wide string implementation files.

## Important APIs and Data Structures

Important definitions are `Wvoid`, `Wchar`, `Wuchar`, `and Wint`, `which map to char/unsigned char/int or wide-character types when WANT_WIDE` is set.

## Control Flow

There is no runtime flow. Preprocessor conditionals select narrow or wide type aliases before shared implementation files are compiled.

## Dependencies

Direct dependencies: `<features.h>`, `<string.h>`, `<limits.h>`, `<stdint.h>`, `<wchar.h>`, `<wctype.h>`, `<bits/uClibc_uwchar.h>`

## Integration Points

It integrates with files such as `_collate.c` that compile the same logic for byte strings and wide strings.

## Risks

Risks include type alias mismatches, missing wide-character feature guards, and accidental inclusion order changes.

## Test and Build Signals

Signals are builds of both narrow and wide string objects under `UCLIBC_HAS_WCHAR` configurations.
