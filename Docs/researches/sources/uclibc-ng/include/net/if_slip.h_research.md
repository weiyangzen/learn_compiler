# Research: sources/uclibc-ng/include/net/if_slip.h

## Purpose
Provides the uClibc `<net/if_slip.h>` compatibility include by forwarding to the Linux SLIP header.

## Important APIs/Data Structures
No local APIs or structs are defined. The exported surface is whatever `<linux/if_slip.h>` provides for SLIP line discipline and interface constants.

## Control Flow
Simple include-guarded forwarding header.

## Dependencies
Depends directly on `<linux/if_slip.h>`.

## Integration Points
Used by legacy SLIP configuration or diagnostic tools that include the libc namespace path instead of the kernel path.

## Risks
The public surface is tied to installed kernel headers. Cross-builds can see different declarations depending on kernel header version.

## Test/Build Signals
A compile-only include test is the main signal; deeper behavior depends on Linux kernel SLIP support.
