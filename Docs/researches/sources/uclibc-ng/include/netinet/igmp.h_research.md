# Research: sources/uclibc-ng/include/netinet/igmp.h

## Purpose
Defines BSD-visible IPv4 IGMP packet structure, message constants, and state constants.

## Important APIs/Data Structures
Under `__USE_BSD`, `exports struct igmp`, `IGMP_MINLEN`, message types for membership query/report/leave and routing extensions, timer scale, host/router state constants, and backward-compatible alias names.

## Control Flow
The meaningful public surface is entirely guarded by `__USE_BSD`; without it, the header is nearly empty except for includes and guards.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, `and under BSD mode <netinet/in.h>`.

## Integration Points
Used by multicast tools and packet parsers that include BSD network protocol headers.

## Risks
Callers expecting IGMP declarations without BSD feature macros will not see them. Wire fields require network byte-order handling.

## Test/Build Signals
Compile tests should verify `struct igmp` visibility only in BSD mode and constants such as `IGMP_V2_LEAVE_GROUP`.
