# Research: sources/mold/test/gdb-index-dwarf5.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-dwarf5.sh`
Purpose: more complex `.gdb_index` coverage for DWARF v5, mixed DWARF4/5 inputs, and symbol/type entries. Important symbols/config: chain `fn1`..`fn8`, `trap`, shared object `e.so`; `readelf --debug-dump=gdb_index` must list `fn1` and `char`, and GDB backtrace must traverse all functions. Dependencies/integration: combines version mixing, index contents, runtime, and debugger validation. Risks/study notes: strong end-to-end test for modern debug index generation.
