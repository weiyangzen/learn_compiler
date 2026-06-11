# Research: sources/mold/third-party/zstd/tests/gzip/keep.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/keep.sh`
- Purpose: regression test for `gzip --keep` during both compression and decompression.
- Important symbols/configuration: loops over `k in --keep ''`; uses `op='||'` vs `op='&&'` plus `eval` to assert whether source files remain or disappear; validates verbose `gzip -kv` output contains `created in.gz`.
- Dependencies/integration: relies on `init.sh` helpers, local `gzip` from `PATH`, and `compare` for round-trip content checks.
- Risks/study notes: the `eval`-based predicate is compact but brittle to shell quoting issues. Good file for understanding expected CLI semantics for source-retention behavior.
