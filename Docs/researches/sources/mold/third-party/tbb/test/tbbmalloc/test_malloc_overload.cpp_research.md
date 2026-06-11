# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload.cpp`
- Purpose: major validation suite for malloc/new overload/proxy behavior across standard allocation APIs, libc internals, aligned allocators, C++ `new/delete`, OS-specific replacement mechanisms, and an address-range regression.
- Important symbols/config: replicated internal allocator layout constants (`BackRefIdx`, `LargeMemoryBlock`, `LargeObjectHdr`, `minLargeObjectSize`) let the test inspect large-object headers; `scalableMallocCheckSize` verifies allocation size/ownership; platform-specific helpers cover `memalign`, `valloc`, `pvalloc`, `_aligned_malloc`, zone allocators, and replacement logs. Extensive gating via overload-mode macros and platform checks.
- Dependencies: allocator overload harness, `tbbmalloc_proxy` on Windows, environment helpers, `shared_utils.h`, `_utils.h`, loader APIs, libc allocation internals on Unix, Mach malloc zones on macOS.
- Integration role: this is the central end-to-end test that the replacement allocator actually intercepts system/C++ allocation fronts correctly and preserves expected semantics for size, alignment, and ownership.
- Risks: highly platform- and libc-version-sensitive; it intentionally touches non-portable internals like `__libc_malloc`, `mallinfo`, Mach zones, and Windows replacement logging. Internal-structure replication makes it fragile against allocator layout changes.
- Study notes: `CheckStdFuncOverload`, `CheckNewDeleteOverload`, and `FuncReplacementInfoCheck` are the main behavior probes; the final “address range tracker regression” specifically stresses realloc/remap bookkeeping under concurrency.
