# Research: sources/mold/third-party/zstd/tests/gzip/mixed.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/mixed.sh`
- Purpose: regression for `gzip -cdf` handling of streams containing compressed and uncompressed segments.
- Important symbols/configuration: tests plain input, compressed+plain, and compressed+compressed concatenations; then stress-tests many input sizes including `32831..32833` and `131071..131073` around internal buffer boundaries.
- Dependencies/integration: uses shell pipelines with `gzip`, `compare`, and a manually built size list.
- Risks/study notes: one known-failing scenario is left commented out (“uncompressed input, followed by compressed data”), which documents an intentional coverage gap. Boundary sizes are the important part to study.
