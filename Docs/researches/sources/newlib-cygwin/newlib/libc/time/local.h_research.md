# Research: sources/newlib-cygwin/newlib/libc/time/local.h

## Purpose
Header for the portable newlib time library, defining constants, types, and prototypes consumed by neighboring source files.

## Important APIs/Data Structures
Macros/constants: `SECSPERMIN`, `MINSPERHOUR`, `HOURSPERDAY`, `SECSPERHOUR`, `SECSPERDAY`, `DAYSPERWEEK`, `MONSPERYEAR`, `YEAR_BASE`, `EPOCH_YEAR`, `EPOCH_WDAY`, `EPOCH_YEARS_SINCE_LEAP`, `EPOCH_YEARS_SINCE_CENTURY`, `EPOCH_YEARS_SINCE_LEAP_CENTURY`, `isleap`, plus 4 more. Types/structs: `_reent`.

## Control Flow
Preprocessor guards expose definitions to consumers. It declares/defines macros `SECSPERMIN`, `MINSPERHOUR`, `HOURSPERDAY`, `SECSPERHOUR`, `SECSPERDAY`, `DAYSPERWEEK`, `MONSPERYEAR`, `YEAR_BASE`, `EPOCH_YEAR`, `EPOCH_WDAY`, `EPOCH_YEARS_SINCE_LEAP`, `EPOCH_YEARS_SINCE_CENTURY`, plus 6 more and structures `_reent`; no runtime control flow is present.

## Dependencies
headers `<_ansi.h>`, `<time.h>`, `<sys/_tz_structs.h>`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
ABI drift is the main risk. Changing constants, struct layout, or guard names can break binary compatibility with assembly wrappers, kernel records, or application code.

## Test/Build Signals
Build signal: compile consumers for the target and check that struct sizes, macro values, and prototypes match the target ABI. Runtime coverage comes through APIs that include this header. Source footprint: 41 lines in the listed source file.
