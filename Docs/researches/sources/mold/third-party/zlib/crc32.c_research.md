# Research: sources/mold/third-party/zlib/crc32.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/crc32.c`
- Purpose: optimized CRC-32 implementation with bytewise fallback, braided multiword processing, optional ARM CRC instructions, dynamic/static table generation, and CRC-combine operators.
- Important symbols/config: compile-time tuning via `N`, `W`, `DYNAMIC_CRC_TABLE`, `MAKECRCH`, `ARMCRC32`; core helpers `multmodp()`, `x2nmodp()`, `make_crc_table()`, `get_crc_table()`, `crc32_z()`, `crc32_combine*()`.
- Dependencies: includes `zutil.h`; when `DYNAMIC_CRC_TABLE` is enabled it may use C11 atomics, otherwise a non-thread-safe fallback `once()`; `MAKECRCH` turns the file into a table generator executable.
- Integration role: performance-critical checksum engine for zlib and related callers, plus the exported table accessor used by some asm paths and MiniZip encryption support.
- Risks: dynamic-table fallback without atomics is explicitly not thread-safe; architecture-specific paths depend on compile-time feature macros rather than runtime probing; the braided path is highly macro/endianness dependent and harder to audit.
- Study notes: read in three layers: polynomial math (`multmodp`, combine ops), table generation (`make_crc_table`, `braid`), then hot-path execution (`crc32_z` little/big-endian branches or ARM intrinsic-assembly path).
