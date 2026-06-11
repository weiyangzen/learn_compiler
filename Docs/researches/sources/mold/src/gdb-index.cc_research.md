# Research: sources/mold/src/gdb-index.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/gdb-index.cc`

- Purpose: reads relocated DWARF debug sections and emits a `.gdb_index` section for faster GDB symbol/range lookup.
- Important symbols/configuration:
  - DWARF header structs for v2/v5 and 32/64-bit unit encodings.
  - `get_dwarf_kind`, `find_cu_abbrev`, `read_scalar`, `read_debug_range`, `read_rnglist_range`, and `read_address_ranges` form the manual DWARF parser.
  - `read_pubnames()` consumes `.debug_gnu_pubnames` and `.debug_gnu_pubtypes`.
  - `Compunit` holds CU offset/size, address ranges, and name/type pairs.
  - `write_gdb_index()` builds section header v7, CU table, range table, on-disk hash table, and constant pool.
- Dependencies: `mold.h`, TBB, debug buffers exposed through `Context`, `Chunk`/`CompressedSection`, `HyperLogLog`, `ConcurrentMap`.
- Integration role: post-relocation debug index generation; explicitly runs after other debug sections exist in output form.
- Risks:
  - parsing is manual and strict, with many fatal exits for unsupported DWARF versions/forms;
  - correctness depends on relocated `ctx.debug_*` buffers already being available;
  - `.debug_types` is unsupported elsewhere, limiting compatibility.
- Study notes: names are deduplicated with mold’s own hash/sort path, then stored in GDB’s required hash-table format via `gdb_hash()`.
