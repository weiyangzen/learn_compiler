# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/gzip-compat.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/gzip-compat.sh`
Purpose: tests gzip-compatibility mode via symlinked executable behavior. Key cases: `--fast`, `--best`, and `-n/--no-name` filename suppression. Dependencies: `ZSTD_SYMLINK_DIR`, shell, grep. Integration: covers symlink-mode branches in `zstdcli.c`. Risks/study notes: uses `grep` on `.gz` payload to infer stored filename behavior, which is a coarse but practical check.
