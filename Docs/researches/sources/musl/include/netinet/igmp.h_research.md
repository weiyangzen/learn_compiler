# Research: sources/musl/include/netinet/igmp.h

## Purpose
Defines IGMP message structure and multicast group management constants. The file has 45 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `igmp`. Representative object-like macros/constants include `IGMP_MINLEN`, `IGMP_MEMBERSHIP_QUERY`, `IGMP_V1_MEMBERSHIP_REPORT`, `IGMP_V2_MEMBERSHIP_REPORT`, `IGMP_V2_LEAVE_GROUP`, `IGMP_DVMRP`, `IGMP_PIM`, `IGMP_TRACE`, `IGMP_MTRACE_RESP`, `IGMP_MTRACE`, `IGMP_MAX_HOST_REPORT_DELAY`, `IGMP_TIMER_SCALE`, `IGMP_DELAYING_MEMBER`, `IGMP_IDLE_MEMBER`, `IGMP_LAZY_MEMBER`, `IGMP_SLEEPING_MEMBER`, `IGMP_AWAKENING_MEMBER`, `IGMP_v1_ROUTER`, `IGMP_v2_ROUTER`, `IGMP_HOST_MEMBERSHIP_QUERY`, plus 3 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations.

## Dependencies
Direct includes: `stdint.h`, `netinet/in.h`.

## Integration Points
Depends on `stdint.h`, `netinet/in.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/igmp.h` under the default musl feature profile. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
