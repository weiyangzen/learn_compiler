# Research: sources/mold/third-party/zstd/tests/gzip/null-suffix-clobber.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/null-suffix-clobber.sh`
- Purpose: regression that `gzip -d -S ''` must reject empty suffixes without deleting the input.
- Important symbols/configuration: feeds `yes` into `gzip ---presume-input-tty -d -S '' F.gz`; expects exact stderr `gzip: invalid suffix ''`, empty stdout, and preserved `F.gz`.
- Dependencies/integration: uses `init.sh`, `gzip`, and `compare`.
- Risks/study notes: tests an interactive/error-path combination, so it is useful for auditing destructive behavior on invalid CLI options.
