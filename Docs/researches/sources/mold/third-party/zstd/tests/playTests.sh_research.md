# Research: sources/mold/third-party/zstd/tests/playTests.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/playTests.sh`
- Purpose: massive end-to-end CLI regression suite for `zstd`, format-compatibility modes, dictionary tooling, metadata preservation, frame handling, async I/O, multithreading, and many edge cases.
- Important symbols/configuration: helper wrappers `zstd()`, `datagen()`, `roundTripTest()`, `fileRoundTripTest()`, `assertSameMTime()`, `assertSamePermissions()`; extensive env-driven configuration via `ZSTD_BIN`, `DATAGEN_BIN`, `EXE_PREFIX`, `UNAME`, `OS`, `size`; optional gates for gzip/xz/lz4, sudo/block-device tests, and `--test-large-data`.
- Dependencies/integration: orchestrates binaries from `../programs` and `../tests`, plus many host tools (`diff`, `md5sum`, `tar`, `gzip`, `xz`, `lz4`, `readelf`, `losetup`, `sudo`); this is the highest-level integration script in the visible set.
- Risks/study notes: very broad and platform-sensitive; it assumes a writable working directory and uses many `tmp*` names. `set -e` means subtle command-behavior changes can abort the whole suite early. Use it as a coverage map for CLI surface area.
