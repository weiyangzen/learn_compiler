# Research: sources/mold/third-party/zstd/tests/cli-tests/basic/output_dir.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/basic/output_dir.sh`
Purpose: ensures empty output directory arguments are rejected. Key cases: `--output-dir-mirror=""` and `--output-dir-flat=""`. Dependencies: shell harness. Integration: covers explicit empty-string checks in `zstdcli.c`. Risks/study notes: narrow but important validation for path handling.
