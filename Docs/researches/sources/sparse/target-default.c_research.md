# Research: sources/sparse/target-default.c

## Purpose
`target-default.c` provides a fallback target descriptor for unknown or unspecified machines.

## Important APIs/Data Structures
It exports `const struct target target_default` with `MACH_UNKNOWN`, LP64 bitness, little-endian default, and signed `char`.

## Control Flow
There are no callbacks or active code. Target selection code can use this descriptor when no specific machine target applies.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h` for descriptor definitions and constants.

## Integration Points
The descriptor is declared in `target.h` and acts as the baseline target configuration.

## Risks
The fallback LP64 choice may not match a user's actual host if target detection fails. It has no predefines, builtins, ctype overrides, or ABI hooks.

## Test/Build Signals
Signals include successful linkage of `target_default` and sane baseline type sizes when no target-specific descriptor is selected.
