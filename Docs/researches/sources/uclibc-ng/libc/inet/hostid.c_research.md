# Research: sources/uclibc-ng/libc/inet/hostid.c

## Purpose
Implements host identifier APIs: optional BSD `sethostid` and `gethostid`. It persists an ID in `/etc/hostid` or derives one from the host's IPv4 address.

## Important APIs/Data Structures
Exports `sethostid when __USE_BSD is enabled and always exports gethostid. Uses HOSTID`, `non-cancelable file operations`, `gethostname`, `getaddrinfo`, `struct addrinfo`, `struct sockaddr_in`, `and the _addr` macro.

## Control Flow
`sethostid` requires effective and real uid zero, opens `/etc/hostid`, writes the new ID, and closes. `gethostid` first tries to read `/etc/hostid`; if unavailable, it resolves the local hostname as IPv4 and returns a rotated form of the first address, otherwise zero.

## Dependencies
Depends on filesystem access, non-cancelable syscall wrappers, hostname resolution, `getaddrinfo`, and IPv4 socket address layout.

## Integration Points
Selected by `libc/inet/Makefile.in` for IP-enabled builds. It consumes the same resolver/address APIs provided elsewhere in libc/inet.

## Risks
The loop over `addr` advances incorrectly in the visible code by assigning `addr = results->ai_next`, but it breaks after the first address, limiting impact. Derived IDs are not guaranteed unique, especially for loopback or offline hosts. Partial reads of `/etc/hostid` are accepted.

## Test/Build Signals
Tests should cover permission failure for `sethostid`, readable/unreadable `/etc/hostid`, hostname resolution success/failure, and non-root behavior. Integration tests need filesystem isolation.
