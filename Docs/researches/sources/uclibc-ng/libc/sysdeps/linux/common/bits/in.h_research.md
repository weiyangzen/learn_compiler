# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/in.h

## Purpose
Defines common Linux/uClibc IP socket constants for use behind the public header guarded by `_NETINET_IN_H`. In this subset it supplies IPv4/IPv6 socket option constants and packet info structures.

## Important APIs/Data Structures
Important extracted symbols include `ip_opts`, `in_addr`, `ip_mreq`, `ip_mreqn`, `in_pktinfo`, `IP_OPTIONS`, `IP_HDRINCL`, `IP_TOS`, `IP_TTL`, `IP_RECVOPTS`, `IP_RECVRETOPTS`, `IP_RETOPTS`, `IP_MULTICAST_IF`, `IP_MULTICAST_TTL`, `IP_MULTICAST_LOOP`, `IP_ADD_MEMBERSHIP`, and 94 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_NETINET_IN_H`, `defined __USE_MISC || defined __USE_GNU`, `defined __UCLIBC_HAS_IPV6__ || !defined __UCLIBC_STRICT_HEADERS__`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

