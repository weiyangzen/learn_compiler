# Research: sources/newlib-cygwin/newlib/libc/include/machine/_time.h

## Purpose
This is a machine hook reserved for time-related internals, but in this tree it only enforces inclusion through `<sys/time.h>`.

## Important APIs/data structures
It declares no types, macros, or functions. Its only behavior is an include-time error if `_SYS_TIME_H_` is not already defined.

## Control flow
The preprocessor immediately checks `_SYS_TIME_H_`; if absent, compilation stops with `#error "must be included via <sys/time.h>"`.

## Dependencies
There are no includes. The only dependency is the parent header's guard macro.

## Integration points
The integration point is `<sys/time.h>`, which may include this header as a machine extension point. Direct consumers should not include it.

## Risks
Adding declarations here would affect all `<sys/time.h>` consumers and must preserve the parent-header inclusion model. Direct inclusion failures are intentional and should not be treated as missing functionality.

## Test/build signals
Successful builds that include `<sys/time.h>` are the expected signal. A direct include test should fail, confirming the gating contract remains intact.
