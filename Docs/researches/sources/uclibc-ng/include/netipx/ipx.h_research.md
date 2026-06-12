# Research: sources/uclibc-ng/include/netipx/ipx.h

## Purpose

`ipx.h` provides legacy Novell IPX socket address, routing, interface configuration, and ioctl constants for applications using Linux IPX networking compatibility.

## Important APIs and Data Structures

Important definitions are `struct sockaddr_ipx`, `ipx_route_definition`, `ipx_interface_definition`, `ipx_config_data`, `and the older struct ipx_route_def. Constants cover SOL_IPX`, `node length`, `MTU`, `frame types`, `special interface types`, `route flags`, `and SIOCAIPX*/SIOCIPX*` ioctls.

## Control Flow

The header is declarative. Control flow happens in callers that populate IPX structures and pass them to socket or ioctl operations; the macros map legacy fields such as `sipx_special` and `sipx_action` onto existing structure members.

## Dependencies

It depends on `<features.h>`, `<sys/types.h>`, `and <bits/sockaddr.h> for feature gates`, `integer aliases`, `and sa_family_t`.

## Integration Points

Integration points are AF_IPX sockets, network interface configuration tools, routing utilities, and source expecting glibc-compatible `<netipx/ipx.h>` declarations.

## Risks

Risk centers on obsolete kernel support and structure ABI expectations. The `unsigned long` fields vary by word size, so kernel ioctl compatibility must be checked on each target ABI.

## Test and Build Signals

Signals include compiling IPX address/ioctl users, validating structure sizes on target architectures, and confirming the target kernel exposes IPX support if runtime testing is needed.
