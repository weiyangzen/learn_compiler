# Research: sources/mold/third-party/zstd/tests/gzip/trailing-nul.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/trailing-nul.sh`
- Purpose: regression for acceptance of exactly one trailing NUL byte after a gzip stream.
- Important symbols/configuration: builds `0.gz`, `00.gz`, `1.gz` with differing trailing bytes; expects exit codes matching loop variable values (`0`, `00`, `1`) and only successful decompressions for the valid trailing-NUL cases.
- Dependencies/integration: uses `init.sh`, `gzip`, `compare`.
- Risks/study notes: depends on shell numeric parsing of `00` as zero and encodes expectations in exit status rather than stderr matching. It is a compact malformed-trailer test.
