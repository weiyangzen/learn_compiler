# Research: sources/lttng-tools/src/vendor/msgpack/lttng-config.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/lttng-config.h`
- Purpose: LTTng-specific config shim that derives msgpack endianness macros from project endian compatibility headers.
- Important symbols/config: includes `<common/compat/endian.hpp>` and sets `MSGPACK_ENDIAN_LITTLE_BYTE` / `MSGPACK_ENDIAN_BIG_BYTE` from `BYTE_ORDER`.
- Dependencies/integration/risk: this file is what binds generic msgpack code to LTTng’s endian abstraction; if `BYTE_ORDER` values or include ordering change, all pack/unpack byte-order helpers are affected.
