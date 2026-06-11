# Research: sources/mold/CMakeLists.txt

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/CMakeLists.txt`
- Purpose: top-level build definition for mold. Configures executable, bundled/system dependencies, sanitizer/LTO/static options, generated config/git-hash files, per-target template instantiation, tests, and install rules.
- Important symbols/config: project version `2.41.0`; options like `MOLD_USE_MOLD`, `MOLD_LTO`, `MOLD_USE_ASAN/TSAN/MSAN`, `MOLD_MOSTLY_STATIC`, `MOLD_USE_MIMALLOC`, `MOLD_USE_SYSTEM_TBB`; target list `MOLD_TARGETS`; custom target `git_hash`; helper `mold_instantiate_templates`.
- Dependencies/integration: uses CMake modules (`CheckSymbolExists`, `CTest`, `GNUInstallDirs`), bundled third-party libs (`zlib`, `blake3`, `zstd`, `mimalloc`, `tbb`), platform-specific source selection, and generated `config.h`.
- Risks/study notes: template-instantiation strategy is central to build scalability and reproducibility; options intentionally avoid feature toggles; some paths are platform-specific and sanitizer-specific, so small changes can affect portability widely.
