# Research: sources/uclibc-ng/include/netinet/in_systm.h

## Purpose
Defines BSD networking aliases for fixed-size network-order integer types.

## Important APIs/Data Structures
Exports typedefs `n_short as u_int16_t`, `n_long as u_int32_t`, `and n_time as u_int32_t`.

## Control Flow
No runtime or conditional flow; typedefs are declared inside C linkage wrappers.

## Dependencies
Includes `<sys/cdefs.h>` and `<sys/types.h>`.

## Integration Points
Used by BSD protocol headers such as ICMP definitions that refer to network-order timestamp and integer aliases.

## Risks
Names imply native `short`/`long`, but comments note they are fixed network protocol sizes rather than actual native type widths. Misinterpreting this can break wire parsing on LP64 systems.

## Test/Build Signals
Compile-only tests should include the header and static-check typedef sizes where available.
