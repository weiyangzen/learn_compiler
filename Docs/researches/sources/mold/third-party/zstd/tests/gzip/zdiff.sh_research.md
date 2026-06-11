# Research: sources/mold/third-party/zstd/tests/gzip/zdiff.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/zdiff.sh`
- Purpose: regression test for `zdiff` on compressed inputs, including unequal and equal cases.
- Important symbols/configuration: builds expected classic diff output for `a.gz` vs `b.gz`; expects exit status `1` and exact diff text, then verifies `zdiff a.gz a.gz` succeeds with no stdout/stderr.
- Dependencies/integration: uses `init.sh`, `gzip`, `zdiff`, `compare`.
- Risks/study notes: covers both semantic diff output and quiet-success behavior, so it is a good reference for wrapper-tool expectations.
