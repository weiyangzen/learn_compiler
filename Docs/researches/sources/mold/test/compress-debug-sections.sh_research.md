# Research: sources/mold/test/compress-debug-sections.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/compress-debug-sections.sh`
Basic compressed-debug-sections test for zlib. `readelf -WS` must show compressed `.debug_info` and merged/compressed `.debug_str`, covering debug-section replacement and merged-section handling.
