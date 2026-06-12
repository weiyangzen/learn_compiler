# Research: sources/newlib-cygwin/newlib/libc/string/ffsll.c

## Purpose
Returns the one-based index of the least significant set bit in a `long long`.

## Important APIs/Data Structures
Primary symbol(s): `ffsll`. Included interfaces: `strings.h`.

## Control Flow
The implementation is a thin wrapper around `__builtin_ffsll`, keeping the public symbol in libc while relying on compiler lowering.

## Dependencies
Depends only on interfaces visible from its includes (`strings.h`).

## Integration Points
Integrated as a `<strings.h>` bit-scan compatibility helper; consumers rely on compiler builtins lowering correctly for the target ABI.

## Risks
The zero case must remain defined, and most-significant-bit functions must not pass zero into count-leading-zero builtins.

## Test/Build Signals
Test zero, one, high-bit-only values, all-bits-set values, and ABI widths for int/long/long long.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/ffsll.c` from work item `group_006663`. The source has 34 line(s); extracted symbols: `ffsll`.
