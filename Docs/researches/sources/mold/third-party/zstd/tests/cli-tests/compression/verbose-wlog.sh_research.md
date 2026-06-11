# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/verbose-wlog.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/verbose-wlog.sh`
Purpose: exercises verbose listing/output around high compression and long mode. Key cases: `-vv -19` compress+list and `--long` variant. Dependencies: `platform.sh`, shell, `zstd`. Integration: checks user-visible reporting of window-related metadata. Risks/study notes: no explicit greps, so mostly a smoke test for verbose paths.
