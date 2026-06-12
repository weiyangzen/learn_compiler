# Research: sources/uclibc-ng/include/arpa/nameser_compat.h

## Purpose
This header provides BIND 4 compatibility names and the legacy DNS `HEADER` bitfield structure on top of the newer `nameser.h` API.

## Important APIs/Data Structures
It defines `HEADER with endian-dependent DNS flag bitfields and maps old constants such as PACKETSZ`, `QUERY`, `T_A`, `C_IN`, `GETSHORT`, `and PUTLONG to NS_* or ns_*` names.

## Control Flow
There is no runtime flow. Preprocessor branches choose bitfield layout based on `__BYTE_ORDER`.

## Dependencies
It depends on `<endian.h>` and on `nameser.h` having defined the modern `NS_*`/`ns_*` symbols.

## Integration Points
It is included by `arpa/nameser.h` when `BIND_4_COMPAT` is enabled, allowing older resolver code to compile.

## Risks
The `HEADER` bitfield layout is compiler- and endian-sensitive. Old macro names can conflict with application symbols or newer DNS libraries.

## Test/Build Signals
Legacy code using `HEADER`, `T_A`, `and GETSHORT should compile when including <arpa/nameser.h>`.
