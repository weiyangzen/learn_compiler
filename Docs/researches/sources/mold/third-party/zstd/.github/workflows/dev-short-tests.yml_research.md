# Research: sources/mold/third-party/zstd/.github/workflows/dev-short-tests.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/dev-short-tests.yml`
- **Purpose / configuration:** Faster CI lane emphasizing build/system integration coverage: Linux kernel freestanding port, benchmarking build, 32-bit `check`, C89/gnu90/c99 compatibility, dynamic library builds, CMake/Meson/Visual Studio/MSYS/Cygwin, external compressor combinations, binary size limits, minimal decompressor macro variants, QEMU cross-runs, pkg-config, PGO, Intel CET, and `icx`.
- **Integration / risks / notes:** This workflow is the broadest build-matrix description in the repo and effectively documents supported toolchains and packaging surfaces. It depends on the top-level `Makefile`, CMake/Meson build trees, Windows solution files, and contrib subprojects. Risk is maintenance burden: many distro/package assumptions, hand-written cross files, and significant surface for bitrot.
