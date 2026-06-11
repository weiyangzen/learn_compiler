# Research: sources/mold/third-party/tbb/cmake/toolchains/riscv64.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/toolchains/riscv64.cmake`
Cross-toolchain file for RISC-V Linux using `riscv64-unknown-linux-gnu-clang(++)` and ld under `CMAKE_FIND_ROOT_PATH`. It constrains library/include discovery to the root path and enables `rv64imafd_zba_zbb` with `lp64d`. Study note: this is a lean cross build entry point with few compatibility checks.
