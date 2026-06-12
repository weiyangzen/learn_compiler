# Research: sources/uclibc-ng/ldso/ldso/avr32/dl-syscalls.h

## Purpose
Acts as the AVR32 architecture placeholder for loader syscall customizations.

## Important APIs/Data Structures
No APIs, macros, or structures are defined directly.

## Control Flow
There is no active code; common syscall wrapper logic includes this file for architecture consistency.

## Dependencies
No local dependencies.

## Integration Points
Included by `dl-syscall.h` when building AVR32 loader syscall wrappers.

## Risks
Any AVR32-specific syscall ABI issue would need to be added here. At present all behavior relies on generic syscall handling.

## Test/Build Signals
AVR32 loader builds and runtime file mapping/stat/open tests validate that generic syscall wrappers suffice.
