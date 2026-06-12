# Research: sources/uclibc-ng/include/net/ppp_defs.h

## Purpose
Wraps Linux PPP base definitions while ensuring time and system types needed by PPP structs are available.

## Important APIs/Data Structures
Defines no local structs beyond forwarding. It requests `time_t`, includes `<sys/types.h>`, and exports PPP frame/protocol/statistics definitions from `<linux/ppp_defs.h>`.

## Control Flow
Include-guarded forwarding with a `__need_time_t` pre-include request before importing kernel PPP definitions.

## Dependencies
Depends on `<time.h>`, `<sys/types.h>`, `and <linux/ppp_defs.h>`.

## Integration Points
Used by `net/if_ppp.h` and user-space PPP tools needing protocol constants and statistics structs.

## Risks
The exported ABI follows kernel headers. Incorrect `time_t` visibility would break structs such as PPP idle/statistics definitions.

## Test/Build Signals
Compile tests should include `<net/ppp_defs.h>` standalone and through `<net/if_ppp.h>`.
