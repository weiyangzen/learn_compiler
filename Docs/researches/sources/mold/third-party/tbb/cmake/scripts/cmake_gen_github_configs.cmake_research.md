# Research: sources/mold/third-party/tbb/cmake/scripts/cmake_gen_github_configs.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/scripts/cmake_gen_github_configs.cmake`
Standalone script to generate packaged `TBBConfig` files for Linux, Windows, and Darwin under a caller-supplied `INSTALL_DIR`. It extracts versions by regex from `version.h` and the root `CMakeLists.txt`, then forwards them to `tbb_generate_config()`. Study note: it is convenient release tooling, but regex-based source scraping is fragile.
