# Research: sources/uclibc-ng/include/a.out.h

## Purpose
This header marks legacy `a.out` binary-format support as unavailable in uClibc.

## Important APIs/Data Structures
It defines a single macro, `__NO_A_OUT_SUPPORT 1`.

## Control Flow
No runtime or preprocessing flow beyond the single definition.

## Dependencies
It has no includes or external dependencies.

## Integration Points
Consumers checking for `a.out` support can use `__NO_A_OUT_SUPPORT` to disable legacy behavior.

## Risks
Software expecting full traditional `<a.out.h>` declarations will fail to compile or must provide compatibility handling.

## Test/Build Signals
Including `<a.out.h>` should succeed but expose no executable-format structures or constants beyond the unsupported marker.
