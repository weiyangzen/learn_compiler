# Research: sources/newlib-cygwin/include/symcat.h

## Purpose
Provides preprocessor token concatenation and stringification helpers for portable symbol construction across ANSI and older pre-ANSI preprocessors.

## Important APIs/Data Structures
Defines `CONCAT2` through `CONCAT6`, `XCONCAT2` through `XCONCAT6`, `STRINGX`, and `XSTRING`. The `X*` variants force macro expansion before concatenation or stringification.

## Control Flow
There is no runtime logic. The preprocessor expands macros, concatenates tokens using `##` where available, or uses comment-pasting fallbacks for old preprocessors.

## Dependencies
Depends on preprocessor feature macros such as `__STDC__` or `ALMOST_STDC`. It does not include other headers.

## Integration Points
Used by portable low-level headers and generated code that need to build symbol names or string constants from macro arguments.

## Risks
The non-ANSI fallback `STRINGX(s) "s"` stringifies literally and is only suitable for legacy configurations. Token pasting can produce invalid tokens if inputs are not carefully constrained.

## Test/Build Signals
Preprocessor-only tests should verify expanded and unexpanded concatenation, stringification, and behavior under configured ANSI and legacy modes.
