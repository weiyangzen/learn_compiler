# Research: sources/newlib-cygwin/newlib/libc/ctype/ctype_.h

## Purpose
This private header selects the default ctype table pointer layout used by byte classification routines.

## Important APIs/Data Structures
It defines ALLOW_NEGATIVE_CTYPE_INDEX for signed-char GCC or Cygwin configurations, declares _ctype_b when needed, and maps DEFAULT_CTYPE_PTR to either _ctype_b + 127 or _ctype_.

## Control Flow
There is only preprocessing control flow: compile-time conditions choose whether negative char indexes are supported through an expanded table.

## Dependencies
It depends on ctype.h for public ctype declarations and on compiler/target macros __GNUC__, __CHAR_UNSIGNED__, COMPACT_CTYPE, and __CYGWIN__.

## Integration Points
ctype_.c consumes this header to define the matching table object, while byte classifiers indirectly depend on the chosen pointer layout through __CTYPE_PTR.

## Risks
A mismatch between this header and ctype_.c table definitions would break classification indexing. The negative-index ABI is target-sensitive and cannot be changed casually.

## Test/Build Signals
Build signals are successful compilation on signed-char, unsigned-char, compact, and Cygwin configurations with consistent DEFAULT_CTYPE_PTR behavior.
