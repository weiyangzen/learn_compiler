# Research: sources/mold/third-party/zstd/tests/gzip/unpack-invalid.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/unpack-invalid.sh`
- Purpose: regression that invalid “unpack” input must fail instead of producing bogus decompressed bytes.
- Important symbols/configuration: iterates over two hard-coded escaped binary payloads written via `printf`; `gzip -d <in >out 2>err` must fail for each.
- Dependencies/integration: uses `init.sh` and `gzip`.
- Risks/study notes: only failure status is checked; it does not assert exact diagnostics or output emptiness. The visible binary fixtures are the primary artifact here.
