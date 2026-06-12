# Research: sources/uclibc-ng/ldso/ldso/microblaze/dl-syscalls.h

## Purpose
Provides the MicroBlaze architecture include slot for ldso syscall customizations.

## Important APIs and Data Structures
No APIs, macros, or data structures are defined; MicroBlaze uses generic loader syscall support.

## Control Flow
There is no executable control flow.

## Dependencies
Depends on the generic syscall wrappers used by ldso.

## Integration Points
Included by the architecture build path to satisfy the `dl-syscalls.h` contract for MicroBlaze.

## Risks
Any MicroBlaze-specific syscall ABI quirk would need to be added here; currently there is no override.

## Test and Build Signals
Successful MicroBlaze ldso compilation is the direct signal. Runtime syscall behavior is covered by loading and mapping shared libraries.
