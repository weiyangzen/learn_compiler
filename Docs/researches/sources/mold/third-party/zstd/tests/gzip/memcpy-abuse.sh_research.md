# Research: sources/mold/third-party/zstd/tests/gzip/memcpy-abuse.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/memcpy-abuse.sh`
- Purpose: regression for an old inflate bug where overlapping regions were copied with `memcpy`.
- Important symbols/configuration: generates a >32 KiB patterned input with `printf wxy%032767d 0 | tee in | gzip > in.gz`; then `gzip -dc` must round-trip cleanly.
- Dependencies/integration: uses `init.sh`, `gzip`, `tee`, and `compare`.
- Risks/study notes: specifically targets decompressor correctness on back-reference overlap, so it is useful when tracing historic inflate bugs rather than general CLI behavior.
