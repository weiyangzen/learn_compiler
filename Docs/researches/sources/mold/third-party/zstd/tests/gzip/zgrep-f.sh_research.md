# Research: sources/mold/third-party/zstd/tests/gzip/zgrep-f.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/zgrep-f.sh`
- Purpose: regression that `zgrep -f -` and some edge forms behave like `grep`.
- Important symbols/configuration: checks stdin-driven pattern file matching, optional Bash process substitution path, and `echo a-b | zgrep -e -`.
- Dependencies/integration: uses `init.sh`, `gzip`, `zgrep`, optionally Bash-specific `<(...)`.
- Risks/study notes: mixed POSIX and Bash-only coverage is deliberate. The Bash block temporarily disables POSIX mode, so shell behavior matters.
