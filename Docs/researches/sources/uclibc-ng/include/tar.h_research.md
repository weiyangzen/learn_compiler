# Research: sources/uclibc-ng/include/tar.h

## Purpose

`sources/uclibc-ng/include/tar.h` defines POSIX tar header field lengths, mode bits, type flags, and magic/version strings. In this subset it should be read as part of the tar archive constants surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _TAR_H 1`
- `#define TSUID 04000`
- `#define TSGID 02000`
- `#define TSVTX 01000`
- `#define TUREAD 00400`
- `#define TUWRITE 00200`
- `#define TUEXEC 00100`
- `#define TGREAD 00040`

## Control Flow

The first control stage is the include guard or local guard macro (`_TAR_H`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

The header has no direct `#include` directives; it is macro/constant-only or relies on the including context for prerequisite names.

## Integration Points

Archive tools use it when reading or writing ustar-compatible headers.

## Risks

Numeric and string constants are format contracts; changes break archive interoperability.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<tar.h>` under the target uClibc-ng configuration.
