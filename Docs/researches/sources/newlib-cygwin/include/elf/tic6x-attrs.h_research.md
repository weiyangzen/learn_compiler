# Research: sources/newlib-cygwin/include/elf/tic6x-attrs.h

## Purpose
Provides the TI C6X ELF attribute tag list as an include fragment parameterized by a caller-defined `TAG` macro.

## Important APIs/Data Structures
Defines attribute entries through `TAG(tag, value)` invocations: `Tag_ISA`, wchar size, stack alignment needed/preserved, DSBT, PID, PIC, array object alignment/expected alignment, ABI compatibility, and ABI conformance.

## Control Flow
There is no standalone include guard or runtime flow. The file intentionally expands according to the caller's `TAG` macro definition.

## Dependencies
Requires the including file to define `TAG` before inclusion. `tic6x.h` uses it to generate an enum.

## Integration Points
TI C6X object attribute parsing and emission consume these tag numbers through `tic6x.h` or any other controlled include site.

## Risks
Including this file without defining `TAG` will not compile. Changing tag values breaks ABI attribute compatibility and readelf attribute decoding.

## Test/Build Signals
Signals include successful compilation of `tic6x.h`, attribute section parsing tests, and readelf display tests for each C6X ABI tag.
