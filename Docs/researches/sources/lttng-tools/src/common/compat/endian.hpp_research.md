# Research: sources/lttng-tools/src/common/compat/endian.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/endian.hpp`
- Purpose: OS portability layer for endian constants, byte-swap helpers, and host/network-endian conversion macros.
- Important symbols: platform branches for Linux/Cygwin, FreeBSD, Solaris, Apple; definitions for `htobe*`, `htole*`, `be*toh`, `le*toh`, `bswap_*`.
- Dependencies/integration: foundational ABI helper for serialized/binary data code across supported OSes.
- Risks/study notes: macro availability depends on libc/feature macros like `__USE_BSD`; unsupported OSes hard-error at compile time.
