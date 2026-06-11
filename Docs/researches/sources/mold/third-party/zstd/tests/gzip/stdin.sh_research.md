# Research: sources/mold/third-party/zstd/tests/gzip/stdin.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/stdin.sh`
- Purpose: verifies `gzip` interprets `-` operands as stdin.
- Important symbols/configuration: runs `gzip -dc in - in < in > out 2>err` and expects output `aaa`, meaning explicit file input plus two stdin reads.
- Dependencies/integration: depends on `init.sh`, `gzip`, and `compare`.
- Risks/study notes: exercises mixed positional/stdin input semantics, which are easy to regress in CLI parsers.
