# Research: sources/mold/third-party/tbb/test/CMakeLists.txt

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/CMakeLists.txt`
Purpose: top-level test build/registration logic for TBB, `tbbmalloc`, `tbbmalloc_proxy`, and hwloc/tbbbind scenarios. Important functions/config: `tbb_add_test`, `tbb_add_c_test`, `tbb_add_lib_test`, hwloc runtime-path helpers, `tbb_add_tbbbind_test`, proxy-test gating on `BUILD_SHARED_LIBS`, `TBBMALLOC_PROXY_BUILD`, and `TBB_SANITIZE`, plus dedicated `test_malloc_whitebox` setup. Dependencies: CTest, `Threads::Threads`, `TBB::*` imported targets, hwloc targets, optional Android launcher scripts, SDE detection, and many shared flag variables. Integration role: defines how allocator-related tests are compiled, linked, and conditionally enabled across platforms. Risks/study notes: condition matrix is large; several tests force `RUN_SERIAL`; global `CMAKE_MSVC_RUNTIME_LIBRARY` mutation affects later targets; allocator overload tests are explicitly disabled for ThreadSanitizer and some Windows ARM64 cases.
