# Research: sources/valgrind/coregrind/pub_core_cpuid.h

## Purpose
Declares Valgrind's direct interface to x86/amd64 CPUID probing.

## Important APIs/Data Structures
On `VGA_x86` or `VGA_amd64`, exports `VG_(has_cpuid)()` and `VG_(cpuid)(eax, ecx, eax_ret, ebx_ret, ecx_ret, edx_ret)`.

## Control Flow
Machine startup or CPU feature logic checks CPUID availability, then queries leaves/subleaves to populate host capability state.

## Dependencies
Includes `pub_core_basics.h`; declarations are architecture-gated.

## Integration Points
Feeds machine capability detection, VEX arch info setup, and instruction support decisions.

## Risks
Calls are only valid on x86-family builds. Incorrect CPUID handling can advertise unsupported host features or hide required ones.

## Test/Build Signals
x86/amd64 builds should compile these declarations; other architectures should not expose them. Runtime CPU feature tests should compare expected CPUID-derived capabilities.
