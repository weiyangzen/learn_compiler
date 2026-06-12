# Research: sources/uclibc-ng/ldso/ldso/arm/dl-inlines.h

## Purpose
For ARM, delegates loader inline helpers to the shared FDPIC implementation.

## Important APIs/Data Structures
No declarations are made directly here. All inline helpers come from `../fdpic/dl-inlines.h`.

## Control Flow
The file contains a single include directive.

## Dependencies
Depends on the relative `../fdpic/dl-inlines.h` header and any context it requires.

## Integration Points
Pulled in through `ldso.h` when `HAVE_DL_INLINES_H` is configured for ARM/FDPIC-related builds.

## Risks
This thin wrapper inherits all behavior and risks from the FDPIC inline header. Path correctness is the only local concern.

## Test/Build Signals
ARM configurations that define `HAVE_DL_INLINES_H` should compile and resolve the FDPIC include path.
