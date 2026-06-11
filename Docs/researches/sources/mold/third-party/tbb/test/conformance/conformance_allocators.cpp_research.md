# Research: sources/mold/third-party/tbb/test/conformance/conformance_allocators.cpp

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_allocators.cpp`
Conformance tests for `cache_aligned_allocator`, `tbb_allocator`, and optionally `cache_aligned_resource` via PMR. Test cases cover allocator concept requirements, `max_size`, equality, exception behavior, thread safety, `tbb_allocator::allocator_type()`, and PMR compatibility through shared helpers in `allocator_test_common.h` / `allocator_stl_test_common.h`. Integration role is public-API validation; study note: visible logic here is mostly orchestration around reusable allocator test suites.
