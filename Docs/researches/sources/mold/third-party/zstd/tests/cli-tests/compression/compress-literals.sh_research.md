# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/compress-literals.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/compress-literals.sh`
Purpose: tests explicit literal-compression toggles. Key cases: `--no-compress-literals` and `--compress-literals` across normal and `--fast` levels. Dependencies: shell, `zstd`. Integration: covers `literalCompressionMode` propagation into prefs. Risks/study notes: validates functionality by round-trip only, not by inspecting frame properties.
