# Research: sources/mold/third-party/zstd/tests/gzip/list.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/list.sh`
- Purpose: checks `gzip -l/--list` behavior and output stability when piped.
- Important symbols/configuration: verifies `gzip -l in` fails on uncompressed input; compares direct `gzip -l in.gz >out1` with piped `gzip -l in.gz | cat >out2`.
- Dependencies/integration: depends on `init.sh`, `gzip`, `compare`.
- Risks/study notes: `fail` is never initialized to `0`, so `Exit $fail` depends on empty-argument shell behavior; that is a visible harness fragility. Otherwise this is a small CLI smoke test.
