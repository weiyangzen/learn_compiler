# Research: sources/mold/third-party/tbb/test/common/container_move_support.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/container_move_support.h`
- Purpose: heavy-duty move-semantics and exception-safety harness for container tests, especially allocator-sensitive move construction/assignment.
- Important symbols: tracked element types `Foo`/`FooWithAssign`, leak/limit guards (`TrackFooCount`, `TrackAllocatorMemory`, `LimitFooCountInScope`, `LimitAllocatedItemsInScope`), allocator-arena fixtures, `MoveFixture`, `DefaultStatefulFixtureHelper`, and top-level tests like `test_move_constructor`, `test_move_assignment`, `test_ex_move_constructor`.
- Dependencies/integration: depends on `custom_allocators.h`, `state_trackable.h`, and TBB allocator traits; container-specific traits are expected to provide `container_type`, `container_value_type`, iterators, construction helpers, and equality checks.
- Risks/study notes: many assertions distinguish shallow move versus deep move by comparing element addresses before/after. Exception paths intentionally trigger allocation or element-construction failures, so this file is central to ABI-relevant move/allocator guarantees.
