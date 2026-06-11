# Research: sources/mold/test/compress-debug-sections-zstd.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/compress-debug-sections-zstd.sh`
End-to-end zstd debug compression smoke test. It dumps `.debug_info`, strips the ELF compression header, and verifies `zstdcat` can decompress the payload. This checks on-disk format compatibility, not just section flags.
