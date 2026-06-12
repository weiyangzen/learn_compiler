# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_templ.h

## Purpose
Small template header that exposes the private `PW_peek_space` accessor for active piecewise instantiations.

## Important APIs and Data Structures
After including `isl_pw_macro.h`, it declares `FN(PW,peek_space)(__isl_keep PW *pw)` returning a borrowed `isl_space *`.

## Control Flow
The header has no runtime flow; it gives other templates a way to access an object's space without taking ownership.

## Dependencies
Includes `isl/space.h` and `isl_pw_macro.h`; requires the includer to define `PW`. Local file signals: 6 lines; includes `isl/space.h`, `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Used by templates that need a borrowed space accessor without including the full piecewise implementation.

## Risks
Borrowed-space lifetime must be respected by callers. Missing `PW` macro definitions produce invalid declarations.

## Test and Build Signals
Build success of consumers is the main signal; static analysis can catch accidental attempts to free the borrowed return.
