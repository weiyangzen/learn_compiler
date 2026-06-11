# Research: sources/mold/third-party/zlib/zlib.map

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/zlib.map`
- Purpose: ELF symbol version script for the shared library.
- Important symbols/configuration: Version nodes from `ZLIB_1.2.0` through `ZLIB_1.2.12`, explicit global symbol additions per release, and a `local` block hiding internal helpers like `inflate_fast`, `inflate_table`, allocation helpers, and `_ *`.
- Dependencies/integration: Used by Unix-like linkers to version exported symbols and preserve backward compatibility across zlib releases.
- Risks: It must stay synchronized with the actual exported implementation and intended public ABI. Accidentally removing a symbol from the right version node or changing visibility would break existing dynamically linked consumers.
- Study notes: This file is a compact changelog of ABI growth. It also shows which “undocumented” symbols were intentionally frozen into the shared-library interface.
