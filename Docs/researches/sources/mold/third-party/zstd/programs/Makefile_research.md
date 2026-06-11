# Research: sources/mold/third-party/zstd/programs/Makefile

Source group: `group-007447-0458aa7b6c34`
Grouped report: `Docs/researches/groups/group-007447-0458aa7b6c34_research.md`

## `sources/mold/third-party/zstd/programs/Makefile`
Purpose: build script for zstd CLI variants and install/manpage flows; it wires bundled library sources into multiple executable configurations.

Important symbols/configuration:
- Includes `../lib/libzstd.mk`, so source lists and common flags come from library-side make metadata.
- Source grouping variables: `ZSTDLIB_COMMON_SRC`, `ZSTDLIB_COMPRESS_SRC`, `ZSTDLIB_DECOMPRESS_SRC`, `ZDICT_SRC`, `ZSTDLEGACY_SRC`.
- Reproducibility: most source lists are `$(sort ...)`.
- Feature autodetection via compile probes: pthread, zlib, lzma, lz4.
- Per-feature CPP/LD flags: `THREAD_CPP`, `ZLIBCPP`, `LZMACPP`, `LZ4CPP`, corresponding link flags.
- Variant targets toggle compile-time feature macros: `ZSTD_LEGACY_SUPPORT`, `ZSTD_NOBENCH`, `ZSTD_NODICT`, `ZSTD_NOCOMPRESS`, `ZSTD_NODECOMPRESS`, `ZSTD_NOTRACE`.
- Cached object-dir build path uses `BUILD_DIR=obj/$(HASH_DIR)` with dependency generation via `.d` files.

Dependencies:
- GNU make features, shell tools, compiler, linker, optional libs (`pthread`, `zlib`, `liblzma`, `liblz4`), `ronn` for manpages, platform install utilities.
- Windows resource compilation path via `windres`.

Integration role:
- Defines how the vendored zstd CLI is built within the repository, including reduced-function binaries and PGO flow.
- Encodes platform support, installation layout, and compile-time capability negotiation that affect shipped program behavior.

Risks:
- Feature detection shells out and compiles temp probes; cross-compilation or unusual toolchains may mis-detect capabilities.
- Variant macros materially change code paths and available commands/features; debugging runtime differences requires matching build target.
- `zstd-dll` narrows local source list and links against shared `libzstd`; that shifts ABI dependency from in-tree objects to external library versioning.
- `clean` removes `obj/*` recursively and temp/profile artifacts; safe here, but broad.

Study notes:
- The default `zstd` target is two-phase: first computes a cache dir, then links from `BUILD_DIR`, then conditionally copies the finished binary if content hash differs.
- `zstd-small`, `zstd-compress`, and `zstd-decompress` are useful to understand how CLI functionality is compiled out through preprocessor defines.
- Install/uninstall logic is only enabled for a platform whitelist and creates alias symlinks (`zstdcat`, `unzstd`, `zstdmt`).
