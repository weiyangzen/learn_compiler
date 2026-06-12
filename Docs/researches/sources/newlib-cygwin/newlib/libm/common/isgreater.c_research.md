# Research: sources/newlib-cygwin/newlib/libm/common/isgreater.c

## Purpose
`isgreater.c` contains documentation text for the quiet relational comparison macros in `<math.h>`, such as `isgreater`, `isgreaterequal`, `isless`, `islessequal`, `islessgreater`, and `isunordered`.

## Important APIs/Data Structures
The file documents macro APIs rather than defining executable code in the visible source. The described APIs are quiet floating-point comparisons that avoid raising invalid exceptions for NaN operands.

## Control Flow
There is no runtime control flow in this source. The content is consumed by the documentation generation pipeline through the `.def`/chew tooling registered in `common/Makefile.inc`.

## Dependencies
The documented macros live in `<math.h>`. The file's build role depends on newlib's documentation extraction tooling and `LIBM_CHEWOUT_FILES` entries.

## Integration Points
`common/Makefile.inc` lists `isgreater.def` in `LIBM_CHEWOUT_FILES`, tying this documentation to libm manual generation. User-facing behavior is provided by math headers, not by this C source as an object implementation.

## Risks
Documentation can drift from actual macro behavior in `<math.h>`. Because the file is documentation-heavy, build failures may appear in manual generation rather than object compilation.

## Test/Build Signals
Signals include successful documentation extraction and generated man pages matching the macro names. Behavioral tests should live against `<math.h>` macros, especially NaN comparisons and non-exception behavior.
