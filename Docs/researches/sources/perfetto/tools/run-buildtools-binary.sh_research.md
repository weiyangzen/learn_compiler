# Research: sources/perfetto/tools/run-buildtools-binary.sh

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/run-buildtools-binary.sh`
- Purpose: sourced shell helper that `exec`s a platform-specific binary from `buildtools/<os>/$CMD`.
- Important symbols/config: must be sourced, not executed; derives `PROJECT_ROOT`; maps `uname` to `mac`, `linux64`, or `freebsd64`; expects caller to set `CMD`.
- Dependencies/integration: wrapper for shell tooling that wants repo-pinned prebuilts rather than system binaries.
- Risks/study notes: interface is implicit (`CMD` environment variable, shell sourcing); missing quoting around `${BASH_SOURCE[0]%/*}` is acceptable here but stylistically brittle.
