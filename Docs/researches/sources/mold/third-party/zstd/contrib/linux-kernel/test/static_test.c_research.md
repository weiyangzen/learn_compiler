# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/static_test.c

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/static_test.c`
- **Purpose / symbols:** Smoke test that directly includes `decompress_sources.h` and exercises `zstd_init_dctx()` / `zstd_decompress_dctx()` on a hard-coded empty zstd frame using allocated workspace. `CONTROL` aborts on failure.
- **Dependencies / role / risks / notes:** Validates the single-TU decompressor embedding path used for kernel boot/decompression scenarios. It depends on the generated kernel wrapper API plus the direct inclusion bundle. Risk is narrow coverage: only empty-frame decompression is tested, but it is valuable because it probes the static inclusion model specifically.
