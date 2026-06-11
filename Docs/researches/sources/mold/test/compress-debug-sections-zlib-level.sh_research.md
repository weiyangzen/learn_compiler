# Research: sources/mold/test/compress-debug-sections-zlib-level.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/compress-debug-sections-zlib-level.sh`
Checks zlib debug compression level handling. Level 0 should yield a larger executable than level 9, both should mark `.debug_info` compressed, and invalid levels must fail with clear diagnostics. This maps to `compress_debug_sections` option validation.
