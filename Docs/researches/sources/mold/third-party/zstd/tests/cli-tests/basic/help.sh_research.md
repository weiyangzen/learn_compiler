# Research: sources/mold/third-party/zstd/tests/cli-tests/basic/help.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/basic/help.sh`
Purpose: smoke test help output paths. Key cases: `-h`, `-H`, `--help`. Dependencies: shell plus `println`/`zstd`. Integration: exercises early-exit help handling in `zstdcli.c`. Risks/study notes: only checks successful execution, not exact output text.
