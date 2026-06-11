# Research: sources/mold/third-party/zstd/tests/cli-tests/decompression/golden.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/golden.sh`
Purpose: smoke test that all files in golden decompression corpus pass recursive test mode. Key case: `zstd -r -t "$GOLDEN_DIR"`. Dependencies: `ZSTD_REPO_DIR`, shell. Integration: corpus-level decompression compatibility check. Risks/study notes: only validates test mode, not extracted output contents.
