# Research: sources/uclibc-ng/include/sys/cdefs.h

## Purpose

`sources/uclibc-ng/include/sys/cdefs.h` defines the compiler-compatibility macros that almost every uClibc-ng public header relies on for prototypes, symbol visibility, inlining, attribute annotations, namespace redirects, and C/C++ linkage. In this subset it should be read as part of the compiler and libc annotation helpers surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_CDEFS_H 1`
- `#define __P(args) args`
- `#define __PMT(args) args`
- `#define __CONCAT(x,y) x ## y`
- `#define __STRING(x) #x`
- `#define __ptr_t void *`
- `#define __long_double_t long double`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_CDEFS_H`, `__P`, `__PMT`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

The header has no direct `#include` directives; it is macro/constant-only or relies on the including context for prerequisite names.

## Integration Points

It is normally pulled in by `features.h or by headers that need __BEGIN_DECLS`, `__THROW`, `__attribute__ wrappers`, `__REDIRECT`, or transparent namespace handling. Any compiler front end, preprocessor model, or libc header importer has to understand this file before interpreting higher-level APIs.

## Risks

This header is deliberately dense with compiler-version branches. The main risks are mis-expanding attributes, losing exception specifications in C++, changing ABI names through redirect macros, or breaking non-GCC compatibility paths. Small macro changes can cascade through nearly every system header.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/cdefs.h>` under the target uClibc-ng configuration; use macro expansion tests because this header's behavior is primarily compile-time.
