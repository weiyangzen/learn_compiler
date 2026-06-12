# Research: sources/musl/include/netdb.h

## Purpose
Declares resolver and network database interfaces, including `getaddrinfo`, `getnameinfo`, service/protocol/host entries, and legacy reentrant helpers. The file has 157 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `addrinfo`, `netent`, `hostent`, `servent`, `protoent`. Function declarations include `getaddrinfo`, `freeaddrinfo`, `getnameinfo`, `gai_strerror`, `sethostent`, `endhostent`, `setnetent`, `endnetent`, `setservent`, `endservent`, `setprotoent`, `endprotoent`, `__h_errno_location`, `herror`, `hstrerror`, `gethostbyname_r`, `gethostbyname2_r`, `gethostbyaddr_r`, plus 2 more. Representative object-like macros/constants include `AI_PASSIVE`, `AI_CANONNAME`, `AI_NUMERICHOST`, `AI_V4MAPPED`, `AI_ALL`, `AI_ADDRCONFIG`, `AI_NUMERICSERV`, `NI_NUMERICHOST`, `NI_NUMERICSERV`, `NI_NOFQDN`, `NI_NAMEREQD`, `NI_DGRAM`, `NI_NUMERICSCOPE`, `EAI_BADFLAGS`, `EAI_NONAME`, `EAI_AGAIN`, `EAI_FAIL`, `EAI_NODATA`, `EAI_FAMILY`, `EAI_SOCKTYPE`, plus 8 more. Function-like macros include `h_errno`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `netinet/in.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `size_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `__cplusplus`.

## Integration Points
Integrates DNS resolver code, `/etc/services` and protocol databases, socket address definitions from `netinet/in.h`, and legacy resolver state.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netdb.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
