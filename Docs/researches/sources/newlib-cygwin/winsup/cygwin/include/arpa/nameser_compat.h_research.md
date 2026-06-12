# Research: sources/newlib-cygwin/winsup/cygwin/include/arpa/nameser_compat.h

## Purpose
Provides BIND 4 compatibility names and the legacy DNS `HEADER` bitfield structure on top of the modern `nameser.h` interface.

## Important APIs/Data Structures
`HEADER` models the DNS header with endian-dependent bitfields for flags and counts. The header aliases old constants such as `PACKETSZ`, `QUERY`, `NOERROR`, `T_A`, `C_IN`, `GETSHORT`, and `PUTLONG` to modern `NS_*`, `ns_o_*`, `ns_r_*`, `ns_t_*`, and `NS_GET/PUT` names.

## Control Flow
There is no runtime control flow. Preprocessor branches select bitfield order according to `BYTE_ORDER`.

## Dependencies
It includes `<endian.h>` and assumes modern names from `arpa/nameser.h` are already available when included through that header.

## Integration Points
Legacy resolver code can compile against older BIND names while using the modern Cygwin resolver implementation. `nameser.h` includes this file when `BIND_4_COMPAT` is defined.

## Risks
The `HEADER` bitfield layout is compiler- and endian-sensitive, as the comment notes. Legacy aliases can conflict with generic identifiers like `DELETE`, `ADD`, or `NOERROR`.

## Test/Build Signals
Build legacy resolver code that uses `HEADER`, `T_A`, `C_IN`, and `GETSHORT`. Tests should validate header flag layout on little-endian Cygwin and alias values against `nameser.h`.
