# Research: sources/mold/test/compressed-debug-info.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/compressed-debug-info.sh`
Regression for already-compressed input DWARF (`-gz=zlib`). Linking two such objects must produce valid debug info (`dwarfdump` succeeds) and still contain `.debug_info`. This covers input decompression/re-emission paths.
