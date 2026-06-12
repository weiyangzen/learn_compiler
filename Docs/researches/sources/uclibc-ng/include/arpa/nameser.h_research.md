# Research: sources/uclibc-ng/include/arpa/nameser.h

## Purpose
This header exposes BIND-style DNS message constants, record/class enums, parsing structures, byte-order helpers, and resolver helper prototypes.

## Important APIs/Data Structures
Important data structures include `ns_msg`, `ns_rr`, `ns_tsig_key`, `and ns_tcp_tsig_state. It defines DNS section`, `flag`, `opcode`, `rcode`, `update-operation`, `type`, `class`, `key`, `and certificate enums; DNSSEC constants; packet size constants; NS_GET16/NS_GET32/NS_PUT16/NS_PUT32; accessor macros; and prototypes such as ns_initparse`, `ns_parserr`, `ns_name_ntop`, `ns_name_pton`, `ns_name_pack`, `and ns_name_uncompress`.

## Control Flow
There is no implementation flow. The inline byte macros do advance caller-supplied pointers while reading/writing network-order integers.

## Dependencies
It depends on system integer typedefs from `<sys/param.h>`, `<sys/bitypes.h> or <sys/types.h>`, `and <sys/cdefs.h>. It includes nameser_compat.h when BIND_4_COMPAT` is defined.

## Integration Points
Resolver implementations and DNS-aware applications use this with resolver source files that implement the declared `__ns_*` functions.

## Risks
Pointer-advancing byte macros evaluate pointer arguments in mutation contexts. Structures expose fixed maximum name buffers. Compatibility aliases can collide with external BIND/libresolv headers if mixed.

## Test/Build Signals
Compile DNS parser code using `ns_initparse`/`ns_parserr`; unit tests should parse a known DNS packet and verify section counts and record fields.
