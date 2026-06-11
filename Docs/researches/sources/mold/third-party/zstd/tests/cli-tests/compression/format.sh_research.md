# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/format.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/format.sh`
Purpose: tests alternate output formats. Key cases: `--format=zstd` always, and conditional gzip/lz4/xz/lzma support based on help output. Dependencies: shared `format.sh`, shell, `zstd`. Integration: covers format selection and filename extension handling. Risks/study notes: support detection via help text may miss mismatches between advertised and actual capability.
