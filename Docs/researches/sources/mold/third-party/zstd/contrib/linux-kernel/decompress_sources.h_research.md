# Research: sources/mold/third-party/zstd/contrib/linux-kernel/decompress_sources.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/decompress_sources.h`
- **Purpose / symbols:** Single-translation-unit include list for decompression-only sources, intended for kernel boot/decompressor use. It defines `ZSTD_DISABLE_ASM 1` and directly includes selected `.c` files plus `zstd_decompress_module.c`.
- **Integration / risks / notes:** Critical integration artifact for kernel-side decompressor embedding; it bypasses normal compilation units to make a self-contained decompression TU. Risk is include-order fragility and hidden dependence on source files being safe to include transitively.
