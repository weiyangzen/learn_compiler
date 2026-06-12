# Research: sources/uclibc-ng/libc/inet/addr.c

## Purpose
Provides multiple IPv4 address conversion helpers behind selector macros: numeric parsing, dotted-quad formatting, classful network/host extraction, and address construction.

## Important APIs/Data Structures
Conditional APIs include `inet_aton`, `inet_addr`, `inet_ntoa_r`, `inet_ntoa`, `inet_makeaddr`, `inet_lnaof`, `and inet_netof. Important data types are struct in_addr`, `in_addr_t`, `classful masks/shifts from <netinet/in.h>`, `and the internal INET_NTOA_MAX_LEN` buffer size.

## Control Flow
Each `L_*` macro enables one API branch. `inet_aton` validates four decimal octets and writes network byte order. `inet_addr` wraps `inet_aton`. `inet_ntoa` converts bytes to decimal text through `_int10tostr`. The classful helpers use `ntohl`, class macros, masks, and shifts to compose or extract address parts.

## Dependencies
Depends on standard inet headers, byte-order helpers, `<bits/uClibc_uintmaxtostr.h>`, and wrapper files such as `inet_aton.c` that select individual branches.

## Integration Points
Built as several object files by `libc/inet/Makefile.in`; each wrapper includes this file with a different selector macro. Exports hidden libc definitions for internal address conversion callers.

## Risks
The parser here accepts only strict four-part decimal dotted quads despite comments about historical shorthand/octal/hex forms. `inet_ntoa` uses a static buffer and is not thread-safe. Classful address helpers preserve legacy semantics that may surprise modern code.

## Test/Build Signals
Build all selector wrappers. Runtime tests should cover valid/invalid dotted quads, null output pointer validation in `inet_aton`, static-buffer behavior of `inet_ntoa`, and class A/B/C boundary values.
