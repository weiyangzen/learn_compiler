# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/adapt.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/adapt.sh`
Purpose: exercises adaptive compression mode. Key cases: basic `--adapt` round-trip and verbose log grep for “faster speed , lighter compression”, including with `--no-progress`. Dependencies: `datagen`, `grep`, shell. Integration: covers adaptive-mode plumbing and user-visible verbosity. Risks/study notes: log-string matching is fragile and performance-sensitive.
