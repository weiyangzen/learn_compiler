# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/stream-size.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/stream-size.sh`
Purpose: tests streaming input size hints. Key cases: `--stream-size` and `--size-hint` on piped `datagen` output. Dependencies: `datagen`, shell, `zstd`. Integration: covers prefs fields `streamSrcSize` and `srcSizeHint`. Risks/study notes: round-trip-only validation.
