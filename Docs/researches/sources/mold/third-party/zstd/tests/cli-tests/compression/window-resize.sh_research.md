# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/window-resize.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/window-resize.sh`
Purpose: regression test around large-window streaming without content size. Key cases: generate 1 GiB input, compress with `--long=30 -1 --single-thread --no-content-size`, then list metadata. Dependencies: `datagen`, shell, `zstd`. Integration: covers window resizing/reporting behavior. Risks/study notes: expensive test; comments mention noisy stderr but the script itself only removes outputs afterward.
