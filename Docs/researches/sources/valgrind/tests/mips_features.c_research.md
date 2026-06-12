# Research: sources/valgrind/tests/mips_features.c

## Purpose
This probe reports availability of selected MIPS CPU features and platform traits.

## Important APIs/Data Structures
Important functions are `mipsCPUInfo(search_string)` and `go(feature)`. Recognized features include `fpu`, `mips-msa`, `mips32-dsp`, `mips32-dspr2`, `cavium-octeon`, `cavium-octeon2`, `mips-be`, and `mipsr6`.

## Control Flow
On MIPS builds `go` uses compile-time floating-point/endian/ISA macros and `/proc/cpuinfo` string searches. On non-MIPS builds every feature is unrecognized. `main` validates one argument and returns the feature status.

## Dependencies
Depends on Linux `/proc/cpuinfo`, C standard IO/string APIs, and MIPS compiler macros such as `__mips_hard_float`, `_MIPSEB`, and `__mips_isa_rev`.

## Integration Points
Used by MIPS regression tests to gate instruction or ABI-specific cases.

## Risks
`/proc/cpuinfo` string matching is fragile and platform-specific. Compile-time hard-float and ISA revision checks may not reflect all runtime deployment conditions.

## Test/Build Signals
Exit code semantics validate behavior: 0 present, 1 absent, 2 unrecognized/non-MIPS, 3 usage error.
