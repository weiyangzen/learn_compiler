# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/hwcap.h

## Purpose
Provides a common hardware-capability header placeholder for targets without shared HWCAP constants.

## Important APIs/Data Structures
No common HWCAP bit definitions are exported here.

## Control Flow
The header is included when capability constants are requested and remains inert unless an architecture overrides it.

## Dependencies
Depends on architecture-specific headers for meaningful HWCAP values.

## Integration Points
Used by code reading auxiliary vector hardware capabilities or dynamic-loader CPU feature logic.

## Risks
Portable code should not assume HWCAP constants exist on every target.

## Test/Build Signals
Compile auxv/HWCAP consumers on architectures with and without overrides.

