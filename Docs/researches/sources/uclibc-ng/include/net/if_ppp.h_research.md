# Research: sources/uclibc-ng/include/net/if_ppp.h

## Purpose
Provides user-space PPP configuration constants, state flags, statistics request structs, and ioctl numbers.

## Important APIs/Data Structures
Defines PPP sizes/version constants, `SC_* configuration and state bits`, `struct npioctl`, `struct ppp_option_data`, `struct ifpppstatsreq`, `struct ifpppcstatsreq`, `request aliases`, `and ioctl macros such as PPPIOCGFLAGS`, `PPPIOCSMRU`, `PPPIOCSCOMPRESS`, `and SIOCGPPPSTATS`.

## Control Flow
Declarative header flow imports base interface and PPP definitions, then emits ioctl constants built with `_IO*` macros.

## Dependencies
Includes `<sys/types.h>`, `<sys/cdefs.h>`, `<net/if.h>`, `<sys/ioctl.h>`, `and <net/ppp_defs.h>`.

## Integration Points
Used by PPP daemons and tools configuring kernel PPP devices.

## Risks
Ioctl numbers and struct layouts must match the kernel PPP driver. Some fields depend on definitions from `<linux/ppp_defs.h>`.

## Test/Build Signals
Compile tests should instantiate stats/config structs and check ioctl macro availability. Runtime validation requires a PPP-capable kernel/device.
