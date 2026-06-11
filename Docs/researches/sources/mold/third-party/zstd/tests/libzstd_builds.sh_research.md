# Research: sources/mold/third-party/zstd/tests/libzstd_builds.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/libzstd_builds.sh`
- Purpose: build-matrix sanity test for libzstd feature toggles and ELF stack permissions.
- Important symbols/configuration: repeatedly builds `../lib/libzstd.a` under `ZSTD_LIB_COMPRESSION`, `ZSTD_LIB_DECOMPRESSION`, `ZSTD_LIB_DEPRECATED`, `ZSTD_LIB_DICTBUILDER`; inspects object membership with `nm`; checks `GNU_STACK` via `readelf`.
- Dependencies/integration: tied directly to the library makefiles and archive layout; verifies packaging/build configuration rather than runtime behavior.
- Risks/study notes: assumes `nm`, `readelf`, and specific object names such as `zstd_v07.o` and `zbuff_compress.o`. That makes it sensitive to build-system or object-file reorganization.
