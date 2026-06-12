# Research: sources/newlib-cygwin/include/vms/eihvn.h

## Purpose
Defines Alpha VMS image header subsystem-version metadata.

## Important APIs/Data Structures
`struct vms_eihvn` contains a subsystem mask. `struct vms_eihvn_subversion` stores minor and major versions. Macros enumerate subsystem bit positions for base image, memory management, IO, files, scheduler, security, image activator, POSIX, multiprocessing, and related subsystems.

## Control Flow
Readers inspect the mask to determine which subsystem version entries follow or apply, then decode subversion entries in subsystem order.

## Dependencies
Standalone external-format header.

## Integration Points
Used by VMS image compatibility and diagnostics code to report subsystem version requirements.

## Risks
The mask-to-entry mapping is implicit; missing or extra entries can desynchronize parsing. Bit constants are positions, not pre-shifted masks.

## Test/Build Signals
Tests should cover sparse masks, all known subsystem bits, and major/minor byte-order decoding.
