# Research: sources/newlib-cygwin/newlib/libc/string/ffsl.c

## Purpose
Returns the one-based index of the least significant set bit in a `long`.

## Important APIs/Data Structures
Primary symbol(s): `ffsl`. Included interfaces: `strings.h`.

## Control Flow
The implementation is a thin wrapper around `__builtin_ffsl`, returning zero for an input of zero per compiler builtin semantics.

## Dependencies
Depends only on interfaces visible from its includes (`strings.h`).

## Integration Points
Integrated as a `<strings.h>` bit-scan compatibility helper; consumers rely on compiler builtins lowering correctly for the target ABI.

## Risks
The zero case must remain defined, and most-significant-bit functions must not pass zero into count-leading-zero builtins.

## Test/Build Signals
Test zero, one, high-bit-only values, all-bits-set values, and ABI widths for int/long/long long.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/ffsl.c` from work item `group_006663`. The source has 34 line(s); extracted symbols: `ffsl`.
