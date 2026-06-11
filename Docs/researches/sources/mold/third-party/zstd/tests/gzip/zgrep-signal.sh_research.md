# Research: sources/mold/third-party/zstd/tests/gzip/zgrep-signal.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/zgrep-signal.sh`
- Purpose: ensures `zgrep` exits with the same signal-derived status as a pipeline writing into a broken pipe.
- Important symbols/configuration: uses Perl `POSIX::dup2` to build `write_to_dangling_pipe()`, first learns the host’s baseline signal status via `cat`, then compares `zgrep` against it.
- Dependencies/integration: relies on `init.sh`, `perl`, `POSIX`, `gzip`, `zgrep`.
- Risks/study notes: explicitly works around shell SIGPIPE portability issues, so this file is about signal semantics more than grep functionality.
