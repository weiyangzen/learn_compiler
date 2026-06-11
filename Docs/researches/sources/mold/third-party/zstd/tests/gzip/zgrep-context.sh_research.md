# Research: sources/mold/third-party/zstd/tests/gzip/zgrep-context.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/zgrep-context.sh`
- Purpose: regression for `zgrep -15` context-option passthrough.
- Important symbols/configuration: defines a local `seq()` replacement, first probes native `$GREP -15` support on plain input, skips with `77` if unsupported, then requires identical behavior through `zgrep`.
- Dependencies/integration: uses `init.sh`, `gzip`, `zgrep`, `awk`, and configurable `GREP`.
- Risks/study notes: host grep capability is a prerequisite, so this is intentionally environment-sensitive. The skip path is part of the test design, not a failure.
