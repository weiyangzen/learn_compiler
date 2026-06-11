# Research: sources/mold/third-party/zstd/tests/gzip/helin-segv.sh

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/helin-segv.sh`
Purpose: regression test for a historical crash on malformed compressed input.

Important symbols/configuration:
- Creates a tiny handcrafted `helin.gz` payload from raw bytes.
- Expected decompressed output is two NUL bytes in `exp`.
- Runs `gzip -dc helin.gz` and compares exact output.

Dependencies:
- `init.sh` harness helpers.
- Local `gzip` executable on PATH.

Integration role:
- Ensures the gzip-compatible frontend safely handles a known problematic byte sequence instead of crashing.

Risks:
- Minimal fixture gives strong regression protection for one bug shape, but only for that exact decode path.
- Comment states it is not run by default.

Study notes:
- This is a classic “crasher corpus” test: tiny input, exact expected result, no broader fuzzing logic.
