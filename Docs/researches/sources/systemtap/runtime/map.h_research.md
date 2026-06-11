# Research: sources/systemtap/runtime/map.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/map.h`
- Public/shared map API header used by kernel and dyninst runtimes.
- Defines sizing macros (`HASHTABLESIZE`, `MAPHASHBIAS`), value-type enums (`INT64`, `STRING`, `STAT`, `END`), `key_data`, `struct map_node`, `struct map_root`, `MAP`/`PMAP`, callback typedefs, and `foreach`.
- Pulls in environment-specific list/runtime backends via `linux/map_list.h` or `dyninst/map_list.h`, then `linux/map_runtime.h` or `dyninst/map_runtime.h`.
- Integration role: structural ABI for all runtime associative-array code.
- Study note: `struct map_root` stores hash table heads as a flexible array member with `__counted_by(hash_table_size)`, which is relevant for newer compiler/kernel bounds tooling.
