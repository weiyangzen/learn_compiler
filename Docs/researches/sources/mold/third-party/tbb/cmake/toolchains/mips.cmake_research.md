# Research: sources/mold/third-party/tbb/cmake/toolchains/mips.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/toolchains/mips.cmake`
Cross-toolchain file for MIPS Linux using `mips-img-linux-gnu-*` tools rooted at `CMAKE_FIND_ROOT_PATH`. It forces `THREADS_PTHREAD_ARG=0` for old `FindThreads` behavior and injects a very specific MIPS64r6 flag set. Risk is heavy specialization to one toolchain and ABI.
