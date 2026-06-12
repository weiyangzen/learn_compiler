# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/sparc/internaltypes.h

## Purpose
Documents architecture-specific NPTL support in `internaltypes.h`.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol.

## Control Flow
Control is mostly compile-time selection through includes and macros.

## Dependencies
Includes `"../internaltypes.h"`.

## Integration Points
Compiled only for the selected sparc sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
ABI size/layout drift, private-vs-shared futex flag mistakes, and errno convention mismatches are the main risks for this NPTL layer.

## Test/Build Signals
Primary signal is successful target build plus focused NPTL runtime coverage for this API family.
