# Research: sources/uclibc-ng/include/protocols/routed.h

## Purpose

`routed.h` defines historical Routing Information Protocol packet structures and timer constants used by BSD `routed`-style daemons.

## Important APIs and Data Structures

Important structures are `struct netinfo`, `holding a destination sockaddr and metric`, `and struct rip`, `holding command/version plus either route entries or a trace file name. Macros expose union fields`, `RIP command values`, `HOPCNT_INFINITY`, `MAXPACKETSIZE`, and route update/expiry timers.

## Control Flow

The header has no functions. Consumers parse or build RIP packets by inspecting `rip_cmd`, `rip_vers`, `and the rip_nets` array, then apply timer constants in their daemon event loops.

## Dependencies

It depends on `<sys/socket.h>` for `struct sockaddr`.

## Integration Points

Integration points are legacy network daemons, protocol test fixtures, and source ports expecting `<protocols/routed.h>` from BSD/glibc systems.

## Risks

Risks include obsolete protocol semantics, structure padding across ABIs, and the fact that RIP version and metric constants may not match modern routing protocol expectations.

## Test and Build Signals

Signals are compile checks for routed-compatible code and packet-size/layout tests for `struct rip` before exchanging data with other implementations.
