# Research: sources/uclibc-ng/include/uchar.h

## Purpose

`sources/uclibc-ng/include/uchar.h declares char16_t`, `char32_t`, and conversion functions between multibyte state and 16/32-bit character units. In this subset it should be read as part of the C11 Unicode conversion API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _UCHAR_H`

Important type declarations include:
- `typedef unsigned short char16_t;`
- `typedef unsigned char32_t;`

Exported or inline callable declarations include:
- `size_t c16rtomb(char *__restrict, char16_t, mbstate_t *__restrict);`
- `size_t mbrtoc16(char16_t *__restrict, const char *__restrict, size_t, mbstate_t *__restrict);`
- `size_t c32rtomb(char *__restrict, char32_t, mbstate_t *__restrict);`
- `size_t mbrtoc32(char32_t *__restrict, const char *__restrict, size_t, mbstate_t *__restrict);`

## Control Flow

The first control stage is the include guard or local guard macro (`_UCHAR_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <wchar.h>`.

## Integration Points

It layers on `<wchar.h>` for `mbstate_t` and `size_t`, then exports C11 conversion entry points for applications that use UTF-16/UTF-32 style interfaces.

## Risks

The typedefs can conflict with C++ built-in character types or compiler modes if guards are wrong. Runtime correctness also depends on locale and multibyte conversion implementations.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<uchar.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
