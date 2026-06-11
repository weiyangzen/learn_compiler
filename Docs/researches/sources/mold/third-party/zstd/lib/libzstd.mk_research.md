# Research: sources/mold/third-party/zstd/lib/libzstd.mk

Source group: `group-007446-d637ecc465ea`
Grouped report: `Docs/researches/groups/group-007446-d637ecc465ea_research.md`

## `sources/mold/third-party/zstd/lib/libzstd.mk`
- Purpose: shared makefile fragment that discovers zstd sources, sets feature flags, and derives compiler/linker settings for building the library.
- Important symbols/configuration: `ZSTD_LIB_MINIFY` is the top-level size-tuning switch and cascades into `ZSTD_LEGACY_SUPPORT`, `HUF_FORCE_DECOMPRESS_X1/X2`, `ZSTD_FORCE_DECOMPRESS_SEQUENCES_SHORT/LONG`, `ZSTD_NO_INLINE`, and `ZSTD_STRIP_ERROR_STRINGS`. Other important toggles are `ZSTD_NO_ASM`, `ZSTD_LEGACY_MULTITHREADED_API`, and the compressor exclusion flags.
- Dependencies: relies on `make`, shell tools (`sed`, `grep`, `ls`, hashing tools, compiler feature probes), `zstd.h` for version extraction, and wildcard discovery over `common/`, `compress/`, `decompress/`, `dictBuilder/`, `legacy/`, and `deprecated/`.
- Integration role: this file determines whether legacy sources like `legacy/zstd_v07.c` are even compiled. It adds `-DZSTD_LEGACY_SUPPORT=$(ZSTD_LEGACY_SUPPORT)` globally and populates `ZSTD_LEGACY_FILES` by matching legacy source versions when support is enabled.
- Risks: source selection is environment-sensitive and somewhat non-obvious. `ZSTD_LIB_MINIFY` silently changes API/behavioral build properties by disabling legacy support by default and stripping error strings/inlining. Feature probes alter flags opportunistically, so different toolchains can produce materially different binaries.
- Study notes: the legacy inclusion rule is the key line for this subset: when `ZSTD_LEGACY_SUPPORT < 8`, `legacy/*.c` files are filtered into the build; otherwise they are omitted. The file also unconditionally appends amd64 assembly sources unless `ZSTD_NO_ASM` is set.
