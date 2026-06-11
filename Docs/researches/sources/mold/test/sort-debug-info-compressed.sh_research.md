# Research: sources/mold/test/sort-debug-info-compressed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sort-debug-info-compressed.sh`
Purpose: verifies compressed DWARF32 debug info sorts before DWARF64 in final output regardless of input order. Important symbols/config: one object with zlib-compressed DWARF32, one with zstd-compressed DWARF64; map files must list `/a.o:(.debug_info)` before `/b.o:(.debug_info)` in both link orders. Dependencies/integration: debug-section sorting independent of compression format. Risks/study notes: `MOLD_DEBUG=1` aids deterministic introspection.
