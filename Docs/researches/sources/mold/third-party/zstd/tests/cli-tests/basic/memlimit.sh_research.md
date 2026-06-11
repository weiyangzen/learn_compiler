# Research: sources/mold/third-party/zstd/tests/cli-tests/basic/memlimit.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/basic/memlimit.sh`
Purpose: validates numeric-suffix parsing for `--memory`. Key cases: rejects bogus suffixes/strings and accepts plain, `K`, `KB`, `KiB`, `M`, `MB`, `MiB`. Dependencies: shell harness and `die`. Integration: directly covers `readU32FromChar()`/`NEXT_UINT32` behavior in CLI parsing. Risks/study notes: strong parser regression test because accepted/rejected suffixes are explicit.
